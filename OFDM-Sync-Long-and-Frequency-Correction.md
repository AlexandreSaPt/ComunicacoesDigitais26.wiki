Still in the preamble, there is another type of symbol which is sent: the Long Training Sequence. 

This sequence is composed of 2 long symbols, each of about 4us, making it a total of 8us duration.

In contrast with the short training sequence, this one utilizes all of the 52 subcarriers, all with the same magnitude and phase.

# Frequency Correction

Offset estimation, in a perfect environment, is a relatively simple concept. By computing the autocorrelation coefficient between the recieving signal and the one received 16 samples before (which is the sample size of a short sequence symbol) and knowing the threshold (with a high enough window size), since the sequence is cyclic, it is possible to calculate where in the frame we are. 
However, problems start to arise when this autocorrelation is met with noise and frequency offset between the transmitter and the receiver. And actually this will be a problem that will always exist between these 2, because the local oscillator frequency in both is not corrected.

## Estimation Using the Short Training Sequence
By taking the short training sequence and we calculate the autocorrelation when these copies of the signal are perfectly aligned, i.e. $r(n + L) = r(n)$, then the imaginary part cancels out.

```math
\sum_{n=0}^{L-1} r^*(n) \cdot r(n+L) = \sum_{n=0}^{L-1} r^*(n) \cdot r(n) = \sum_{n=0}^{L-1} |r(n) |^2
```

However, when they are not and the LO are not in sync, then we get imaginary content, which is not necessarily a problem for frame detection, but could mean data loss if left untreated.

So, to calculate the frequency offset of our local oscillator, we can take advantage to what happens when the oscillator has a fixed frequency with a slight offset. Let's try to calculate the autocorrelation of this periodic signal $r(n)$ of period $L$ when there is a voltage offset of $\Delta f$

```math

r(n+L) = r(n) \cdot e^{j 2\pi \Delta f L T_s}

```

we get:



```math

\sum_{n=0}^{L-1} r^*(n) \cdot \left[ r(n) \cdot e^{j 2\pi \Delta f L T_s} \right] = \left( \sum_{n=0}^{L-1} |r(n)|^2 \right) e^{j 2\pi \Delta f L T_s} = \left( \sum_{n=0}^{L-1} |r(n)|^2 \right)\angle(j 2\pi \Delta f L T_s)

```

So, by taking the argument and dividing it by 16 we get the phase rotation accumulated per single sample step, or $df$, that we can then use to make a sample-by-sample correction of the input signal.

Therefore, we can estimate the value of the offset with the given formula

```math
\hat{\mathrm{d}f} = \frac{1}{16} \arg \left( \sum_{n=0}^{N_{\text{short}} - 1 - 16} s[n] \bar{s}[n+16] \right)
```
and then we multiple the sample number by this value to obtain the total phase rotation as per the formula (note that this phase rotation increases with the number of samples)
```math
s(n) = s(n)e^{i(n \cdot \hat{df})}
```


## Long seq
### symbol alignment




