# Phase Offset Correction

Since the transmitter and receiver are not synchronized, a phase offset is introduced into the received signal. To compensate for this distortion, this block analyzes the four pilot subcarriers. Upon receiving the `ofdm_start` tag from the **Sync Long** block, the equalizer resets its internal counter and tracks the index of each incoming OFDM symbol. 

According to the IEEE 802.11a/g/p standard, the pilot subcarriers are located at predefined FFT indices: **11, 25, 39, and 53**. The goal is to measure the phase error at these four fixed positions and perform a linear regression to estimate and correct the phase offset across all data subcarriers.

## The Calculations Behind

First, the variance of the pilot indices is calculated. This is obtained by summing the squares of the pilot subcarrier indices, dividing by four, and subtracting the square of their mean ($m_x$). Because the pilot positions are fixed by the standard, both $m_x$ and the variance remain constant throughout execution:

$$m_x = \frac{11 + 25 + 39 + 53}{4} = 32$$

$$\text{var} = \frac{11^2 + 25^2 + 39^2 + 53^2}{4} - m_x^2 = 245$$

Secondly, the covariance is computed using the unwrapped phase angles of the four pilot subcarriers. After removing the known BPSK pilot polarity ($P_i \in \{+1, -1\}$), the phase angle $p_i$ of each pilot $Y[k_i]$ is obtained relative to the previous pilot:

$$p_1 = \arg\big(P_1 \cdot Y[11]\big)$$

$$p_i = \arg\Big(P_i \cdot Y[k_i] \cdot \big(P_{i-1} \cdot Y[k_{i-1}]\big)^*\Big) + p_{i-1}, \quad i \in \{2, 3, 4\}$$

Although this differential step seems to overcomplicate obtaining a simple angle, it is strictly necessary. The output of the $\arg$ function is bounded between $-180^\circ$ and $180^\circ$ ($-\pi$ and $\pi$ radians). If a phase angle reaches, for example, $190^\circ$, $\arg$ wraps it to $-170^\circ$. Without unwrapping, the linear regression would misinterpret this wrap-around as an abrupt $360^\circ$ jump.

With the unwrapped angles ($p_1, p_2, p_3, p_4$), we compute their mean ($m_y$) and the covariance by averaging the product of each angle and its respective index, then subtracting $m_x \cdot m_y$:

$$m_y = \frac{p_1 + p_2 + p_3 + p_4}{4}$$

$$\text{cov} = \frac{11 p_1 + 25 p_2 + 39 p_3 + 53 p_4}{4} - (m_x \cdot m_y)$$

Geometrically, the variance represents the squared spread of the indices, while the covariance captures how the phase angles vary with those indices. Dividing the covariance by the variance yields the rate of phase change per subcarrier — the slope of the linear regression, denoted as $\beta$:

$$\beta = \frac{\text{cov}}{\text{var}}$$

Once the slope is known, the y-intercept (phase offset at index 0), $\alpha_m$, is calculated as:

$$\alpha_m = m_y - \beta \cdot m_x$$

Together, $\beta$ and $\alpha_m$ define the regression line used to estimate the phase error at every subcarrier index.

Once the linear regression parameters are determined, phase error compensation for each data subcarrier $n$ is performed by estimating the accumulated phase offset using the line equation, $\hat{\phi}[n] = \beta \cdot n + \alpha_m$. Mathematically, a received symbol $Y[n] = X[n]e^{j\phi[n]}$ is rotated in the complex plane by an angle $\phi[n]$ relative to the original transmitted constellation point $X[n]$. To reverse this rotation without altering the signal's amplitude, $Y[n]$ is multiplied by a unit-magnitude complex phasor with the opposite angle, $e^{-j\hat{\phi}[n]}$ (applying an inverse rotation via Euler's formula):

$$\hat{X}[n] = Y[n]e^{-j(\beta \cdot n + \alpha_m)} = X[n]e^{j(\phi[n] - \hat{\phi}[n])}$$

Thus, whenever the linear estimate closely approximates the actual offset ($\hat{\phi}[n] \approx \phi[n]$), the phase difference cancels out ($e^{j0} = 1$), and the estimated symbol $\hat{X}[n]$ recovers its original alignment along the real and imaginary axes of the constellation.

### How It Is Done in Code

In the C++ implementation, the unwrapped pilot phases are extracted using the complex conjugate (`conj`) of each preceding pilot:

```cpp
double p1 = arg( p * in[11]);
double p2 = arg( p * in[25] * conj(p * in[11])) + p1;
double p3 = arg( p * in[39] * conj(p * in[25])) + p2;
double p4 = arg(-p * in[53] * conj(p * in[39])) + p3;
```

where `p` is the symbol's pilot polarity ($+1$ or $-1$), and `-p` accounts for the inverted base polarity of the fourth pilot.

Next, the mean index `mx` and the variance `var` are computed:

```cpp
double mx = (11.0 + 25 + 39 + 53) / 4;
double var = (((11.0 * 11.0) + (25.0 * 25.0) + (39.0 * 39.0) + (53.0 * 53.0)) / 4) - (mx * mx);
```

Using the unwrapped angles, the code calculates the mean phase `my` and the covariance `cov`:

```cpp
double my = (p1 + p2 + p3 + p4) / 4;
double cov = (((p1 * 11) + (p2 * 25) + (p3 * 39) + (p4 * 53)) / 4) - (mx * my);
```

Finally, the slope `beta` and intercept `alpha` are obtained:

```cpp
double beta = cov / var;
double alpha = my - beta * mx;
```

Using the linear regression parameters, the code estimates and corrects the phase offset for each data subcarrier in the following loop:

```cpp
for (int n = 0; n < 64; n++) {
	if ((n == 11) || (n == 25) || (n == 32) || (n == 39) || (n == 53) || (n < 6) || (n > 58)) {
		continue;
	} else {
		out[o] = in[n] * exp(gr_complex(0, -n * beta - alpha)) * gr_complex(1 / avg_mag, 0);
		o++;
	}
}
```

Here, the phase offset is estimated and corrected for all 48 data subcarriers, while skipping the four pilot subcarriers (`11`, `25`, `39`, and `53`), the central DC null subcarrier (`32`), and the guard-band null subcarriers (`0` to `5` and `59` to `63`). Simultaneously, multiplying by `1 / avg_mag` normalizes the signal's amplitude based on the average pilot magnitude.

# Magnitude Correction

The OFDM equalizer block performs more than phase offset correction; it also applies a basic magnitude correction. Using the four pilot subcarriers, the block computes an average magnitude, assumes a roughly uniform amplitude across all subcarriers, and normalizes each data subcarrier by multiplying it by the inverse of this average. This keeps the output amplitude consistent across packets rather than swinging between large and small magnitudes.

$$m_{\text{avg}} = \frac{|Y[11]| + |Y[25]| + |Y[39]| + |Y[53]|}{4}$$

## Limiting Modulations

Because this magnitude correction is only a rough approximation, it has little impact on BPSK and QPSK, which encode information in phase rather than amplitude. In higher-order QAM schemes (such as 16-QAM and 64-QAM), however, magnitude is essential because constellation points can share the same phase and differ only in amplitude. This limits this implementation to BPSK and QPSK modulations.

<img width="256" height="258" alt="Gemini_Generated_Image_wtmkvwwtmkvwwtmk" src="https://github.com/user-attachments/assets/e2aa6657-187d-4155-ad70-95e38b3b5773" />

## How It Is Done in Code

The average pilot magnitude is calculated as follows:

```cpp
double avg_mag = (abs(in[11]) + abs(in[25]) + abs(in[39]) + abs(in[53])) / 4;
```

Each data subcarrier is then normalized together with the phase correction:

```cpp
out[o] = in[n] * exp(gr_complex(0, -n * beta - alpha)) * gr_complex(1 / avg_mag, 0);
```

Here, in[n] is the received symbol at subcarrier index n, exp(gr_complex(0, -n * beta - alpha)) applies the phase compensation described earlier, and gr_complex(1 / avg_mag, 0) wraps the inverse average magnitude into a complex value with zero imaginary part so the multiplication type-checks cleanly in C++.
