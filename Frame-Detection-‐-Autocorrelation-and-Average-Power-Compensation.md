<img width="1836" height=auto alt="image" src="https://github.com/user-attachments/assets/cea5555d-73df-476b-ae76-1b3cd66cf7ae" />
Each IEEE 802.11a frame starts with a short preamble sequence, which consists of a pattern that spans 16 samples and repeats ten times.

Given that this patter is known, it is possible identify when this pattern appears in the signal to be able to identify and syncronize the beginning of the frame.

To do this, we can calculate the correlation between the incoming signal and the signal which was received 16 samples before. If it is in fact the short preamble sequence, there will be high correlation and it will pass the "preamble threshold". If this is done in a high enough window, we can correctly identify it. The window used is 48 samples.

In the block diagram in the figure, we can identify that all of the above blocks are used to perform the autocorrelation and identify the beginning of the frame. To do that, we start by calculating the autocorrelation using the following formula

$$
\mathrm{a}[n] = \sum_{k=0}^{N_{\mathrm{win}}-1} \mathrm{s}[n+k]\overline{\mathrm{s}}[n+k+16].
$$

As we can see in the block diagram, we multiply the signal with its delayed complex conjugated. After that, we implement a FIR filter, which in this case is done by setting all of its coefficients to 1.

<img width="2773" height=auto alt="image" src="https://github.com/user-attachments/assets/8fa653f4-424e-4c17-9174-5f3fe5c1705a" />

After that, in order to be independent of the absolute level of incoming samples, we normalize the autocorrelation with the average power p, given by the formula

$$
\mathrm{p}[n] = \sum_{k=0}^{N_{\mathrm{win}}-1} \mathrm{s}[n+k]\overline{\mathrm{s}}[n+k];
$$

Which is being calculated by the block diagram below.

<img width="1796" height=auto alt="image" src="https://github.com/user-attachments/assets/f99714a0-62cf-442f-a020-32baa21bce59" />


Finally, we calculate the "autocorrelation coeficient" by

$$
\mathrm{c}[n] = \frac{|\mathrm{a}[n]|}{\mathrm{p}[n]}.
$$

Which is the resulf of this divide block below.

<p align="center">
  <img width="408" height="auto" alt="image" src="https://github.com/user-attachments/assets/c4b690c5-6a45-4f67-b105-bc4df794cd59" />
</p>


## Autocorrelation Example
Method:
For this test it was used the wifi recording file named Sample3_20MHz_Channel100.bin, available in the Wifi_Project_Baseband_recordings folder. Using the gnuradio-companion, the file Data_Top_Block_Recording3.bin was obtained connecting a Head and a File Sink Blocks. The Head block is used to limit the number of samples in the file, in order to have a smaller file whereas the File Sink writes the samples in the file. After that, a MatLab script was made to plot the data and find the first time the treshold value was surpassed. 

As we can see in the image below, when a package is detected the correlation function will pass the treshold set, in this example, to 0.8.

<img width="771" height="604" alt="TopBlockAutocorrelationPlot1" src="https://github.com/user-attachments/assets/30cf9644-cb9e-4398-9580-6369f8477383" />
