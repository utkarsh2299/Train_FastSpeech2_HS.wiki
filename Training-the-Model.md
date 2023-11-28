Welcome to the Train_FastSpeech2_HS.

Details about wavfile:

_**soxi <wavfile>**_

Wave files can be processed at 48 KHz or 22.05 KHz. It is important that based on the sampling rate of audio files, all the feature extraction parameters should be set accordingly in the TTS training code.

Downsampling audio files to 22050 Hz (required if training systems with audio files at 22.05 kHz)-- for all files in a directory:

**_**for f in *.wav; do sox -S $f -r 22050 "<output_folder>/$f"; done**_**

