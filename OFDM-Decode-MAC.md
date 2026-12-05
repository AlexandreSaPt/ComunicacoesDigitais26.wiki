# Demodulate

Each subcarrier reaches the block with a known modulation and coding rate, provided by previous processing stages. This information comes from the SIGNAL field, which uses 4 bits to indicate the rate/modulation and 12 bits to specify the length in bytes of the PSDU (including the MAC header, payload, and FCS, or Frame Check Sequence). The remaining 8 bits consist of 1 reserved bit, 1 parity bit, and 6 tail bits set to zero, totaling 24 bits for the SIGNAL field.

Using the modulation and coding rate defined by the standard, the block compares each received symbol against the theoretical constellation points for the packet's modulation (such as by minimum distance). Each constellation point maps to a bit pattern defined by the standard, using Gray mapping so neighboring points differ by only a single bit and reduce bit errors. After concatenating the bits from all symbols, they are converted into bipolar values: a demodulated `1` becomes `+1`, and a `0` becomes `-1`.

# Deinterleave

With this bitstream, deinterleaving can be applied. This follows a slightly different approach from the one used for SIGNAL because SIGNAL has a constant length, allowing those two operations to be precomputed into a lookup table and simplified.

The first permutation performed at the transmitter is given by:

$$i = \left(\frac{N_{\text{CBPS}}}{16}\right) \cdot (k \bmod 16) + \left\lfloor \frac{k}{16} \right\rfloor$$

where $k \bmod 16$ is the remainder of $k$ divided by $16$, $\left\lfloor \frac{k}{16} \right\rfloor$ is the floor (integer part without decimals) of $k / 16$, $N_{\text{CBPS}}$ is the number of coded bits per OFDM symbol, and $k$ is the original bit index before interleaving.

The second permutation reduces the probability that adjacent bits map to the same subcarrier in adjacent positions. It is given by:

$$j = s \cdot \left\lfloor \frac{i}{s} \right\rfloor + \left(i + N_{\text{CBPS}} - \left\lfloor \frac{16 \cdot i}{N_{\text{CBPS}}} \right\rfloor\right) \bmod s$$

where $s = \max\left(\frac{N_{\text{BPSC}}}{2}, 1\right)$ (or $s = \frac{N_{\text{CBPS}}}{N_{\text{SYM}}}$, depending on the notation; in 802.11, $s = \max(N_{\text{BPSC}}/2, 1)$ and $N_{\text{BPSC}}$ is the number of coded bits per subcarrier). Both values are defined by the standard, with $s$ derived from the modulation order ($N_{\text{BPSC}}$, which determines $N_{\text{CBPS}}$ across the 48 data subcarriers).

Once we understand what happens at the transmitter, deinterleaving becomes straightforward. First, we undo the second interleaving stage using:

$$i = s \cdot \left\lfloor \frac{j}{s} \right\rfloor + \left(j + \left\lfloor \frac{16 \cdot j}{N_{\text{CBPS}}} \right\rfloor\right) \bmod s$$

Then, we undo the first interleaving stage using:

$$k = 16 \cdot i - (N_{\text{CBPS}} - 1) \cdot \left\lfloor \frac{16 \cdot i}{N_{\text{CBPS}}} \right\rfloor$$


# Decoding

Just like in OFDM Decode SIGNAL, convolutional decoding is performed using polynomials `0133` and `0171`. Because that was already explained earlier, it is omitted here to highlight only the differences.

## Puncturing Matrix

The preceding block used a fixed modulation and coding rate because that information is critical for everything that follows. To ensure reliable decoding and minimize errors in such a critical field, it always uses BPSK and rate `1/2`, which is the most redundant and lowest-rate combination. When the channel has a good SNR, a faster modulation and coding rate can be used to achieve higher throughput while remaining reliable.

In the receiver, punctured bits are filled with neutral values before Viterbi decoding so the decoder can evaluate paths across the trellis even where bits were dropped. Rather than mainly speeding up the Viterbi algorithm itself, puncturing at the transmitter drops coded bits according to a pattern to increase the effective data rate (fewer redundant bits transmitted per information bit). Which bits are dropped is determined by the coding rate, with each rate defined by a puncturing matrix in the standard. Although puncturing reduces redundancy (and therefore lowers error-correction margin compared to rate `1/2`), it increases throughput while still allowing the decoder to correct some channel and demodulation errors.

# Descrambler

The transmitter scrambles the bits to reduce long sequences of ones or zeros. Long runs of identical bits are an issue for clock recovery, which relies on signal transitions to stay synchronized; without transitions for too long, symbol or bit timing can drift or be lost. In OFDM, constant or repetitive inputs into the IFFT can also concentrate energy or create high peaks, increasing <Expansion term="PAPR">Peak-to-Average Power Ratio, a measure of signal peak power relative to average power.</Expansion> that can push amplifiers into nonlinear operation. Scrambling helps whiten the bit stream and spread energy more evenly across the signal.

# FCS Validation

At this stage, the block receives the SERVICE bits, MAC header, payload, and FCS. To ensure upper MAC layers do not receive corrupted frames, a final integrity check is performed. This stage also strips fields that MAC layers do not need, such as the SERVICE bits and the FCS.

The CRC-32 (32-bit cyclic redundancy check) uses the standard generator polynomial `0x04C11DB7`. The 4-byte FCS appended after the payload is computed so that running the CRC-32 calculation over `[MAC header + payload + FCS]` in GF(2) arithmetic produces a fixed expected residue (`0x2144DF1C` / `558161692`) when no errors are present. If the result does not match the expected residue, the frame is considered corrupted and dropped. If it matches, the frame passes validation, while the 2-byte SERVICE field and 4-byte FCS are stripped before delivering the MPDU to the MAC layer. Note that the SERVICE bits are excluded from the CRC-32 calculation.