All the following files were design to be used with python2 and run at the script folder. Although they might work with python3, it was not tested so may not be expected to. All files were developed to run in a Ubuntu distribution. To have the exact WSL built as the one used, check Setup folder.


# WIFI Recordings (File_creator.py)

In order to record the wifi bit stream a python script was developed. Using the Adalm-Pluto, this script will generate 3 files 512 Mb long per run. Having multiple files will help to avoid errors specifics to the conditions, increasing the overall quality of the tests. The files will be .bin, which will allow the user to use them in the input file at the blocks diagram of the "An IEEE 802.11a/g/p OFDM receiver for GNU radio" paper. 

## How to use it

This file is not quite plug and play as the other ones, as it needs the IP from the Adalm-Pluto. After that, the file should run, being advisible to change the BASE_FILENAME, in order to have a proper organization. 

# Threshold Sweep (threshold_sweep.py)

While elaborating the [OFDM Sync Short](https://github.com/AlexandreSaPt/ComunicacoesDigitais26/wiki/%232-OFDM-Sync-Short-block) block, it was noted that the optimal value for the threshold is not clear, as it dependes on the enviroment. So, in order to try to get the best threshold for different enviroments, a script was develop. Using the files obtain in the prior chapter, the script will count the number of tags applied by the OFDM Sync Short for each threshold. After it, the result will be plot in a png file and the data will be save in a .csv file.

## How to use it

To use this file, the .bin should be placed in the Adalm-Pluto_Recording/"To test". The step for can be control with `thresholds = np.linspace(0.2, 0.9, 80)`. The interval for threshold is [0.2, 0.9] and it will be divided by 80 points. 
This script will analyse each .bin individually and present the results separately, so multiple files can be placed at once.

# Threshold Sweep - Packets (threshold_sweep_pack.py)

After reviewing all the blocks, it was developed a script that, instead of using the tags of the OFDM Sync Short, uses the number of frames that are output by the [OFDM Decode MAC](https://github.com/AlexandreSaPt/ComunicacoesDigitais26/wiki/%236-OFDM-Decode-MAC)
This script will analyse each .bin individually and present the results separately, so multiple files can be placed at once as well.


## How to use it

To use this file, the .bin should be placed in the Adalm-Pluto_Recording/"To test". The step for can be control with 
`TH_MIN = 0.2
TH_MAX = 0.9
PONTOS = 80`.
The interval for threshold is [0.2, 0.9] and it will be divided by 80 points. 
This script will analyse each .bin individually and present the results separately, so multiple files can be placed at once.

