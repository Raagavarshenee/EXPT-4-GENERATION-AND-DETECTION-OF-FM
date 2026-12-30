# EXPT-4-GENERATION-AND-DETECTION-OF-FM
Generation and detection of Frequency Modulation (FM) using SCILAB. Demonstrates FM signal generation by varying the carrier frequency according to the message signal and recovering the original message signal using frequency demodulation. Includes simulation and waveform analysis.
# AIM: 
To write a program for Frequency Modulation and Demodulation using SCILAB and to observe 
and measure the frequency deviation and the modulation index of FM. 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB 
# THEORY: 
Frequency modulation is a type of modulation in which the frequency of the high frequency 
(carrier) is varied in accordance with the instantaneous value of the modulating signal. 
FREQUENCY DEVIATION f and MODULATION INDEX m f : 
The frequency deviation f represents the maximum shift between the   modulated signal 
frequency, over and under the frequency of the carrier. 
We define modulation index m f  the ratio between f and the modulating frequency 
m=  f / fm 
# FREQUENCY MODULATION GENERATION: 
The circuits used to generate a frequency modulation must vary the frequency of a high 
frequency signal (carrier) as function of the amplitude of a low frequency signal (modulating signal). In 
practice there are two main methods used to generate FM. 
# Algorithm 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the modulating signal. 
 Beta: Modulation index, which controls the extent of frequency deviation. 
2. Generate Signals: 
 modulating_signal: Sinusoidal signal used for modulation. 
 carrier_signal: The high-frequency carrier signal. 
 modulated_signal: FM modulated signal calculated by varying the carrier frequency according 
to the modulating signal. 
3. FM Modulation: 
 Modulated_signal is obtained by modulating the carrier signal with the modulating signal. 
4. FM Demodulation: 
 Differentiation: Computes the derivative of the modulated signal to extract frequency 
variations. 
 Envelope Detection: Takes the absolute value to retrieve the envelope of the signal. 
 Low-pass Filtering: Applies a Butterworth low-pass filter to smooth the envelope and recover 
the original modulating signal. 
5. Visualization: 
 Plots the modulating signal, carrier signal, FM modulated signal, and demodulated signal for 
analysis.

 CODE:
 clc;
clear;
close;
am = 8;
fm = 400;
ac = 18;
fc = 4000;
B = 3;
fs = 40000;    
t = 0:1/fs:2/fm;
em = am * sin(2 * %pi * fm * t);
ec = ac * sin(2 * %pi * fc * t);
efm = ac * cos((2 * %pi * fc * t) + B * sin(2 * %pi * fm * t));
figure(1);
subplot(3,1,1);
plot(t, em);
xgrid();
title("Message Signal");
xlabel("Time (s)");
ylabel("Amplitude");
subplot(3,1,2);
plot(t, ec);
xgrid();
title("Carrier Signal");
xlabel("Time (s)");
ylabel("Amplitude");
subplot(3,1,3);
plot(t, efm);
xgrid();
title("Frequency Modulated (FM) Signal");
xlabel("Time (s)");
ylabel("Amplitude");

# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 

# TABULATION 
<img width="1599" height="899" alt="WhatsApp Image 2026-12-29 at 7 06 38 PM" src="https://github.com/user-attachments/assets/bb897ad9-d63f-4f99-90d9-eaea1993024e" />


# CALCULATION 
<img width="899" height="1599" alt="WhatsApp Image 2026-12-29 at 7 06 38 PM (1)" src="https://github.com/user-attachments/assets/2cc9ed75-0496-415b-b47d-bb4b9f7422e7" />


# MODEL GRAPH 
<img width="1551" height="1080" alt="WhatsApp Image 2026-12-29 at 7 06 39 PM" src="https://github.com/user-attachments/assets/61ef34bc-c3f4-415e-b63b-427a5d5f5213" />
 MARK SPLIT-UP:
 <img width="1599" height="725" alt="WhatsApp Image 2026-12-30 at 2 29 53 PM" src="https://github.com/user-attachments/assets/22beb41c-9a83-49cb-a55d-d94de8d41614" />



# RESULT
 Hence,frequency modulation signal is generated and bandwidth is analyzed.
