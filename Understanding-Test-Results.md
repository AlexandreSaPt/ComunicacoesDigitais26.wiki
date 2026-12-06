# Threshold Sweep

## Network Lab and Parking Lot

These results were obtained after recordings were made at FEUP, in the Network Lab and the Students Parking Lot. After recording with `File_creator.py` using the ADALM-Pluto, another script was used to plot the number of tags across different threshold values. Then, `media_csvs.py` was run to average the results for each location, increasing their reliability. The results were extremely similar, as both locations were nearly empty. These results match expectations, showing a plateau followed by a sharp drop ("cliff") and another plateau afterward. The initial plateau is high because even small correlations trigger tags. As the threshold increases, it becomes clear that many of those tags were false positives, causing the count to drop sharply. After that drop, the number of tags stabilizes, as mostly true correlations remain and noise correlations rarely exceed the threshold.

<img width="520" height="300" alt="grafico_FEUPNetworkLab_3_dez_2026_average" src="https://github.com/user-attachments/assets/d146d50e-7250-4d93-ae5e-7c2c25b9d17d" />
<img width="520" height="300" alt="grafico_FEUPParkingLot_3_dez_2026_average" src="https://github.com/user-attachments/assets/ced8729d-16cf-41b0-bfdb-654c83c0e1db" />

## Library

While the Network Lab and Parking Lot results were largely expected, the same cannot be said for the library. The first plot comes from a recording taken in a packed library at 3:00 PM. The result is surprising because high channel noise keeps the correlation elevated across most of the sweep, making the curve look much closer to a straight line than the expected step-like shape due to very poor and demanding channel conditions. The second recording was taken a day later (Friday at 6:00 PM), when the library was fairly quiet with no more than 15 people on the recording floor, at the exact same spot to avoid introducing external variations. This second curve resembles the expected shape much more closely, although it is still fairly noisy and shows a relatively high noise correlation because people across the other floors still create challenging propagation conditions.

<img width="540" height="300" alt="grafico_FEUPLibrary_3_dez_2026_average" src="https://github.com/user-attachments/assets/b357a708-ef10-45a9-a905-567591ae8975" />
<img width="540" height="300" alt="grafico_FEUPLibrary_4_dez_2026_average" src="https://github.com/user-attachments/assets/aafe1c6a-d595-40da-a1ee-945dbf0d3b77" />

# Threshold Sweep - MPDU

After analyzing all the blocks, we noticed a more precise way to determine the optimal threshold value: plotting the number of valid MPDUs output by [OFDM Decode MAC](https://github.com/AlexandreSaPt/ComunicacoesDigitais26/wiki/%236-OFDM-Decode-MAC) as a function of the threshold. After running `threshold_sweep_pack.py`, we averaged the results for each location using `media_csvs.py` to analyze them properly.

The issue with setting the threshold too low is now much clearer. When many tags occur in sequence and [OFDM Sync Long](https://github.com/AlexandreSaPt/ComunicacoesDigitais26/wiki/%233-OFDM-Sync-Long-and-Frequency-Correction) resets its state upon receiving each tag, it is important not to underestimate the threshold even under relatively good channel conditions. Looking at the third plot, it is clear why crowded environments create such a difficult channel, as the packet volume is much higher than in the other tests. Higher traffic demand increases interference and effective channel noise, degrading overall channel quality.

<img width="540" height="300" alt="grafico_wifi_FEUPNetworkLab_3_dez_2026_average" src="https://github.com/user-attachments/assets/353957cc-32ed-432c-a33f-c6b8392c78ec" />
<img width="540" height="300" alt="grafico_wifi_FEUPParkingLot_3_dez_2026_average" src="https://github.com/user-attachments/assets/ce0baa7b-de85-4d50-800b-b8fa19217d3a" />
<img width="540" height="300" alt="grafico_wifi_FEUPLibrary_3_dez_2026_average" src="https://github.com/user-attachments/assets/6db1c467-e69d-4d8e-86dd-6f4923cd57b2" />
<img width="540" height="300" alt="grafico_wifi_FEUPLibrary_4_dez_2026_average" src="https://github.com/user-attachments/assets/b5e09e1f-bde7-42cb-8efc-10422d58ecab" />