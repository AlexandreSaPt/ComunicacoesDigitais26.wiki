# Threshold Sweep

## Network Lab and Parking Lot

These results were obtained after recordings were made at FEUP, in the Network Lab and the Students Parking Lot. After recording with `File_creator.py` using the ADALM-Pluto, another script was used to plot the number of tags across different threshold values. Then, `media_csvs.py` was run to average the results for each location, increasing their reliability. The results were extremely similar, as both locations were nearly empty. These results match expectations, showing a plateau followed by a sharp drop ("cliff") and another plateau afterward. The initial plateau is high because even small correlations trigger tags. As the threshold increases, it becomes clear that many of those tags were false positives, causing the count to drop sharply. After that drop, the number of tags stabilizes, as mostly true correlations remain and noise correlations rarely exceed the threshold.

<img width="540" height="300" alt="grafico_FEUPNetworkLab_3_dez_2026_average" src="https://github.com/user-attachments/assets/d146d50e-7250-4d93-ae5e-7c2c25b9d17d" />
<img width="540" height="300" alt="grafico_FEUPParkingLot_3_dez_2026_average" src="https://github.com/user-attachments/assets/ced8729d-16cf-41b0-bfdb-654c83c0e1db" />

## Library

While the Network Lab and Parking Lot results were largely expected, the same cannot be said for the library. The first plot comes from a recording taken in a packed library at 3:00 PM. The result is surprising because high channel noise keeps the correlation elevated across most of the sweep, making the curve look much closer to a straight line than the expected step-like shape due to very poor and demanding channel conditions. The second recording was taken a day later (Friday at 6:00 PM), when the library was fairly quiet with no more than 15 people on the recording floor, at the exact same spot to avoid introducing external variations. This second curve resembles the expected shape much more closely, although it is still fairly noisy and shows a relatively high noise correlation because people across the other floors still create challenging propagation conditions.

<img width="540" height="300" alt="grafico_FEUPLibrary_3_dez_2026_average" src="https://github.com/user-attachments/assets/b357a708-ef10-45a9-a905-567591ae8975" />
<img width="540" height="300" alt="grafico_FEUPLibrary_4_dez_2026_average" src="https://github.com/user-attachments/assets/aafe1c6a-d595-40da-a1ee-945dbf0d3b77" />

# Threshold Sweep - MPDU

After analyzing all the blocks, it was noticed that there was a more precise way to understand the optimal value for threshold. It was uses the number of MPDU sent by the [OFDM Decode MAC](https://github.com/AlexandreSaPt/ComunicacoesDigitais26/wiki/%236-OFDM-Decode-MAC) in function of the threshold value. After running the script threshold_sweep_pack.py, it was average the results of each location with `media_csvs.py` to proper analyse them.