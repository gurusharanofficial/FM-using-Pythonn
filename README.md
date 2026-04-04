# FM-using-Python

Aim

To implement and analyze frequency modulation (FM) using Python's NumPy and Matplotlib libraries.

Apparatus Required

Software: Python with NumPy and Matplotlib libraries
Hardware: Personal Computer
Theory

Frequency Modulation (FM) is a method of transmitting information over a carrier wave by varying its frequency in accordance with the amplitude of the input signal (message signal). The frequency of the carrier wave is varied according to the instantaneous amplitude of the message signal. The general form of an FM signal is:

Algorithm

1. Initialize Parameters: Set the values for carrier frequency, message frequency, sampling frequency, and frequency deviation.
2. Generate Time Axis: Create a time vector for the signal duration.
3. Generate Message Signal: Define the message signal as a cosine wave.
4. Compute the Integral of the Message Signal: Calculate the integral of the message signal over time.
5. Generate FM Signal: Apply the FM modulation formula to obtain the modulated signal.
6. Plot the Signals: Use Matplotlib to plot the message signal, carrier signal, and modulated signal.

Program
```
import numpy as np    
import matplotlib.pyplot as plt    
Am=14.2    
fm=523   
Ac=28.4    
fc=5230   
fs=52300    
b=5.9     
t=np.arange(0,2/fm,1/fs)    
m = np.cos(2 * np.pi * fm * t)    
c=np.cos(2*np.pi*fc*t)    
s = np.cos(2 * np.pi * fc * t + b * np.cos(2 * np.pi * fm * t))    

plt.subplot(3,1,1)     
plt.plot(t, m)     

plt.subplot(3,1,2)    
plt.plot(t,c)     

plt.subplot(3,1,3)      
plt.plot(t,s)
```

Output Waveform

<img width="699" height="508" alt="Screenshot 2026-03-27 082825" src="https://github.com/user-attachments/assets/859c1b57-92f1-4491-b371-2f42f2997eb2" />

Tabular Column
<img width="1637" height="1532" alt="image" src="https://github.com/user-attachments/assets/9fe8caec-249e-451d-b3a8-74525c9f9a3a" />

Result

The message signal, carrier signal, and frequency modulated (FM) signal will be displayed in separate plots. The modulated signal will show frequency variations corresponding to the amplitude of the message signal.
