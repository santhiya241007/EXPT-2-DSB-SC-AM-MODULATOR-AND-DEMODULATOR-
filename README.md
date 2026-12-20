# EXPT-2-DSB-SC-AM-MODULATOR-AND-DEMODULATOR-
Simulation of DSB-SC AM modulator and demodulator using SCILAB. This experiment demonstrates the generation of a Double Sideband Suppressed Carrier signal and recovery of the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
DSB-SC-AM MODULATOR AND DEMODULATOR 
To write a program to perform DSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm: 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: A sinusoidal signal that will be modulated. 
 Carrier Signal: A high-frequency sinusoidal signal used for modulation. 
3. DSBSC Modulation: 
 Modulated Signal: Multiply the message signal by the carrier signal to 
produce the DSBSC signal. 
4. DSBSC Demodulation: 
 Multiplication: Multiply the modulated signal by the carrier signal to get the 
product of the message signal with itself (i.e., the original message signal plus 
high-frequency components). 
 Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high
frequency components and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal 
after demodulation. 
# Procedure 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION
<img width="1280" height="704" alt="image" src="https://github.com/user-attachments/assets/ad8f9500-09df-4305-8e62-19d3a1f3a2f4" />


# CALCULATION
<img width="1150" height="1280" alt="image" src="https://github.com/user-attachments/assets/07d108f9-a7c8-4fef-b25b-a24c17bf8cb4" />
<img width="905" height="1130" alt="image" src="https://github.com/user-attachments/assets/8dce50ac-4005-4dca-917b-f2eb735b22fa" />


# MODEL GRAPH
<img width="1080" height="889" alt="image" src="https://github.com/user-attachments/assets/4b9b7972-69b2-4c4a-8afb-1e92721cd583" />

# RESULT
<img width="1028" height="558" alt="image" src="https://github.com/user-attachments/assets/fe6b652c-0982-49b6-97c1-4ea75ff71d0e" />

