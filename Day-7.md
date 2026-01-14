Day 7 – Embedded Sensor Data Acquisition and Analysis
Day 7 Activities

On Day 7, two different embedded sensing experiments were conducted using a Raspberry Pi platform.
The focus of this session was on sensor interfacing, data acquisition, and basic analysis using both motion and audio sensors.

1. IMU Sensor Experiment (BMI160)
Overview

In the first experiment, the BMI160 IMU sensor was connected to a Raspberry Pi.
The Raspberry Pi was accessed remotely using PuTTY (SSH connection), allowing real-time sensor data acquisition and storage.

Human motion data were recorded while performing different actions, and the resulting sensor readings were saved as CSV files for further analysis.

Hardware & Connection

Raspberry Pi

BMI160 IMU sensor (accelerometer + gyroscope)

Remote connection via PuTTY (SSH)

Data Collection

IMU sensor values were continuously read and recorded while performing motion-based activities.
The collected data were stored in CSV format, containing time-series measurements of sensor outputs.

Key Files:

bmi160.py : BMI160 sensor interface and data acquisition script

analyze_bmi160.py : Script for analyzing recorded IMU data

bmi160_YYYYMMDD_HHMMSS.csv : Raw IMU sensor data

bmi160_fusion_YYYYMMDD_*.csv : Sensor fusion output data

bmi160_screen_fusion.py : Visualization of fused sensor values

Processing & Analysis

The recorded CSV files were analyzed to observe how sensor values change depending on different human movements.
Sensor fusion techniques were applied to combine accelerometer and gyroscope data, improving motion interpretation and stability.

2. Audio Sensor Experiment (INMP441)
Overview

In the second experiment, an INMP441 digital microphone was connected to the Raspberry Pi to capture audio signals.
The goal was to record raw audio data and analyze its characteristics in both time and frequency domains.

Hardware & Setup

Raspberry Pi

INMP441 I2S digital microphone

Audio Recording

Audio signals were recorded through the microphone and saved in WAV format with different processing stages.

Recorded Files:

rec_key_*.raw.wav : Raw recorded audio signal

rec_key_*.lp.wav : Low-pass filtered audio

rec_key_*.hp.wav : High-pass filtered audio

rec_key_*.bp.wav : Band-pass filtered audio

Audio Analysis & Visualization

Recorded audio data were analyzed and visualized to better understand signal characteristics.

Key Files:

record.py : Audio recording script

analyze_audio.py : Audio signal analysis

visualize_audio.py : Waveform visualization

analyzed_audio.jpeg : Resulting audio analysis image

The effects of different filters on the audio signal were clearly observed through waveform and frequency-based visualizations.
<img width="1784" height="1181" alt="image" src="https://github.com/user-attachments/assets/e287b042-3133-446e-96b6-94dccc59206f" />

