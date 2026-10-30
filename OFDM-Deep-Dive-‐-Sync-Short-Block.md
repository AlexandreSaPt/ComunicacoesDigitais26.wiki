Sync Short Block is a block with 8us length, divided into 10 symbols of 0.8us. The signal sent is known to both the transceiver and the receiver, occupying only 12 subcarriers of the 48, 1 every 4 subcarrier. All of these subcarriers have the exact same magnitude.

This state has a lot of different purposes. First off all, it is used for signal detection. As we can see in the [this wiki page](https://github.com/AlexandreSaPt/ComunicacoesDigitais26/wiki/Frame-Detection-%E2%80%90-Autocorrelation-and-Average-Power-Compensation), this part of the preamble is really necessary as it allows for the receiver to detect it via autocorrelation coefficient calculation. 



***


# References
https://www.ieee802.org/11/Documents/DocumentArchives/1999_docs/91248A-TGa-Preamble-Considerations.doc
https://www.ieee802.org/11/Documents/DocumentArchives/1999_docs/91057A-Liaison-to-MMAC&BRAN-May99.doc