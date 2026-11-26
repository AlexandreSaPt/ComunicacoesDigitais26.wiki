# Block functions


## Deinterleave

This block reverses the interleaving applied at the transmitter. During transmission, interleaving changes bit positions across subcarriers so that a burst error or interference affecting adjacent subcarriers/bits does not corrupt a long, contiguous block of data. Because the errors become spread apart rather than gathered together, the convolutional decoder can recover the information much more reliably.

### In the code

The deinterleave() function reorders the 48 bits using a temporary buffer (tmp) and the permutation table inter[48] defined by the standard, before printing the resulting bits to dout:

```cpp
void deinterleave() {
	double tmp[48];
	for(int i = 0; i < 48; i++) {
		tmp[i] = bits[inter[i]];
	}
	for(int i = 0; i < 48; i++) {
		bits[i] = tmp[i];
	}
	for(int i = 0; i < 48; i++) {
		dout << bits[i] << " ";
	}
	dout << std::endl;
}

int ofdm_decode_signal_impl::inter[48]={0,3,6,9,12,15,18,21,24,27,30,33,36,39,42,45,1,4,7,10,13,16,19,22,25,28,31,34,37,40,43,46,2,5,8,11,14,17,20,23,26,29,32,35,38,41,44,47};
```
## Decoding

The decoding stage processes the deinterleaved `SIGNAL` bits (transmitted using BPSK at a 1/2 code rate across 48 subcarriers) using the Viterbi algorithm to decode convolutional codes and determine the most likely original bit sequence. At each step, the algorithm compares the received bits against the expected outputs and accumulates path metrics. When two paths merge into the same state at the same step, only the most probable path (the survivor path) is kept and the other is discarded to keep computational complexity bounded. After processing the sequence within the configured truncation length, traceback along the best survivor path recovers the estimated original bits. To support this, the decoder relies on the standard generator polynomials (acting as bit masks over the shift register), `0133` and `0171` in octal, corresponding to `1011011` and `1111001` in binary, respectively. At the transmitter, these same masks generate redundant coded bits from the original bit stream to improve resilience against channel interference and reduce packet retransmissions.

The output of this stage is the decoded bit sequence, which contains the 24 recovered bits of the `SIGNAL` field organized into fixed positions:

* **Bits `0–3`:** Rate (`r`) bits indicating the modulation and code rate for the subsequent frame data.
* **Bit `4`:** Reserved bit.
* **Bits `5–16`:** Payload length in bytes.
* **Bit `17`:** Parity bit used to verify the integrity of the preceding 17 bits.
* **Bits `18–23`:** Six tail bits set to zero to terminate the convolutional encoder state.

### Implementation

In the block code, `decode()` configures a `Convolutional_Code` instance using the two generator polynomials (`0133` and `0171`), a constraint length of `7` (matching the 7-bit mask width) and a truncation length of `30`. A larger truncation length gives the Viterbi decoder more steps to merge candidate paths onto a single survivor path before traceback, improving decoding accuracy at the cost of higher memory and latency. It copies the 48 deinterleaved bits into `rx_signal`, resets the decoder state, and runs `decode_tail(rx_signal, decoded_bits)` to produce `decoded_bits`:

```cpp
void decode() {
	Convolutional_Code code;
	ivec generator(2);
	generator(0)=0133;
	generator(1)=0171;
	code.set_generator_polynomials(generator, 7);
	code.set_truncation_length(30);

	vec rx_signal(bits, 48);
	code.reset();
	code.decode_tail(rx_signal, decoded_bits);
}
```


## Printing the Signal

The `SIGNAL` header carries the control parameters needed to interpret the rest of the frame, namely the encoding rate and the payload length. Within the decoded header bits, the first four bits encode the rate value defined by the norm (for instance, encoding BPSK at code rate 1/2), the next twelve bits encode the payload length in bytes, and one bit between them is reserved. Before trusting these parameters, the header undergoes a parity check by comparing the parity computed over the first seventeen bits against the parity bit that follows them; if they do not match, the header is considered corrupted and the frame is rejected.

To determine how many OFDM symbols are required for the data portion of the frame, the total number of bits to be transmitted is divided by the number of useful information bits that fit into a single OFDM symbol for the chosen encoding, rounded up to the next integer because partial symbols cannot be transmitted. The bit count combines 16 service bits (the first seven set to zero and the remaining nine reserved), the payload itself, and 6 tail bits set to zero; because the payload length is specified in bytes, it is multiplied by `8` to express it in bits:

$$N_{\text{symbols}} = \left\lceil \frac{16 + 8 \cdot d_{\text{len}} + 6}{N_{\text{bits/sym}}} \right\rceil$$

Here, $N_{\text{bits/sym}}$ denotes the payload bits carried per OFDM symbol under the active modulation and coding scheme. This differs from the raw constellation capacity per OFDM symbol across 48 data subcarriers — such as 48 bits/symbol for BPSK or 288 bits/symbol for 64-QAM —because the code rate reduces the number of net information bits per symbol.

### Implementation

In the block code, print_signal() implements this logic by iterating over the decoded header bits to accumulate XOR parity, extract the rate code `r` and byte length `d_len`, and verify `parity` against bit index 17. It then matches `r` against the supported rates to assign `d_encoding`, compute `d_copy_symbols` with the corresponding denominator, and log the rate, or report `"unknown encoding"` and return `false` if unrecognized:

```cpp
bool print_signal() {
	int r = 0;
	d_len = 0;
	bool parity = false;
	for(int i = 0; i < 17; i++) {
		parity ^= (bool)decoded_bits[i];
		if((i < 4) && decoded_bits[i]) {
			r = r | (1 << i);
		}
		if(decoded_bits[i] && (i > 4) && (i < 17)) {
			d_len = d_len | (1 << (i-5));
		}
	}
	if(parity != (bool)decoded_bits[17]) {
		dout << "SIGNAL: wrong parity" << std::endl;
		return false;
	}
	if(r == 11) {
		d_encoding = 0;
		d_copy_symbols = (int) ceil((16 + 8 * d_len + 6) / (double) 24);
		dout << "Encoding: 3 Mbit/s   ";
	} else if(r == 15) {
		d_encoding = 1;
		d_copy_symbols = (int) ceil((16 + 8 * d_len + 6) / (double) 36);
		dout << "Encoding: 4.5 Mbit/s   ";
	} else if(r == 10) {
		d_encoding = 2;
		d_copy_symbols = (int) ceil((16 + 8 * d_len + 6) / (double) 48);
		dout << "Encoding: 6 Mbit/s   ";
	} else if(r == 14) {
		d_encoding = 3;
		d_copy_symbols = (int) ceil((16 + 8 * d_len + 6) / (double) 72);
		dout << "Encoding: 9 Mbit/s   ";
	} else if(r ==  9) {
		d_encoding = 4;
		d_copy_symbols = (int) ceil((16 + 8 * d_len + 6) / (double) 96);
		dout << "Encoding: 12 Mbit/s   ";
	} else if(r == 13) {
		d_encoding = 5;
		d_copy_symbols = (int) ceil((16 + 8 * d_len + 6) / (double) 144);
		dout << "Encoding: 18 Mbit/s   ";
	} else if(r ==  8) {
		d_encoding = 6;
		d_copy_symbols = (int) ceil((16 + 8 * d_len + 6) / (double) 192);
		dout << "Encoding: 24 Mbit/s   ";
	} else if(r ==  12) {
		d_encoding = 7;
		d_copy_symbols = (int) ceil((16 + 8 * d_len + 6) / (double) 216);
		dout << "Encoding: 27 Mbit/s   ";
	} else {
		dout << "unknown encoding" << std::endl;
		return false;
	}
}
```
