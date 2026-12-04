# Exp No: 4 Wavelength Division Multiplexing (WDM) Simulation

## Aim 
To simulate a WDM system using Python and analyze channel separation and insertion loss.

## Apparatus/Software Required
	Python (NumPy)
	Google Colab or Jupyter Notebook

## Theory
	WDM allows multiple optical signals at different wavelengths to be transmitted simultaneously over a single fiber.
	Channel spacing determines spectral efficiency and crosstalk.
	Insertion loss is the reduction in signal power due to multiplexing/demultiplexing.

## Formula:
"Insertion Loss (dB)"=P_in-P_out
"Channel Spacing"=Δλ

## 1 Setup Environment
Info
Prepare Python environment for simulation.
	Import NumPy and Matplotlib
	Define channel wavelengths and powers

## 2 Define WDM Parameters
Specify input wavelengths and powers.
Example: λ = [1550, 1552, 1554] nm, Pin = -2 dBm
	Choose 3 channels
	Assign equal input power

## 3 Calculate Output Power
Simulate insertion loss for each channel.
Insertion Loss = Pin - Pout
	Assume ~1 dB loss per channel
	Compute Pout

## 4 Plot WDM Spectrum
Visualize channel separation.
	Use Matplotlib to plot wavelength vs power
	Label each channel peak

## 5 Analyze Results
Success
Interpret the simulation output.
	Channels separated with ~1–2 dB insertion loss
	Verify spacing Δλ = 2 nm

---
## Python Code 

```py

import numpy as np
import matplotlib.pyplot as plt
num_channels = 5
center_wavelength = 1550
channel_spacing = 0.8
bandwidth = 0.2
wavelength = np.linspace(1545, 1555, 2000)
channels = []
for i in range(num_channels):
    lambda_i = center_wavelength + (i - num_channels // 2) * channel_spacing
    spectrum = np.exp(
        -((wavelength - lambda_i) ** 2) / (2 * bandwidth ** 2)
    )
    channels.append(spectrum)
wdm_signal = np.sum(channels, axis=0)
plt.figure(figsize=(8, 4))
for i, ch in enumerate(channels):
    plt.plot(wavelength, ch, linestyle="--", label=f"Ch {i+1}")
plt.xlabel("Wavelength (nm)")
plt.ylabel("Power")
plt.title("Individual WDM Channels")
plt.legend()
plt.grid()
plt.show()
plt.figure(figsize=(8, 4))
plt.plot(wavelength, wdm_signal)
plt.xlabel("Wavelength (nm)")
plt.ylabel("Power")
plt.title("Multiplexed WDM Signal")
plt.grid()
plt.show()
spacings = [0.2, 0.8, 1.6]
plt.figure(figsize=(8, 4))
for spacing in spacings:
    channels = []
    for i in range(num_channels):
        lambda_i = center_wavelength + (i - num_channels // 2) * spacing
        spectrum = np.exp(
            -((wavelength - lambda_i) ** 2) / (2 * bandwidth ** 2)
        )
        channels.append(spectrum)
    wdm_signal = np.sum(channels, axis=0)
    plt.plot(wavelength, wdm_signal, label=f"Spacing = {spacing} nm")
plt.xlabel("Wavelength (nm)")
plt.ylabel("Power")
plt.title("Effect of Channel Spacing in WDM")
plt.legend()
plt.grid()
plt.show()
```
---
## OUTPUT
<img width="691" height="393" alt="image" src="https://github.com/user-attachments/assets/8675f386-422e-4510-9077-21eba8d45c11" />

<img width="691" height="393" alt="image" src="https://github.com/user-attachments/assets/96e0cbcd-746a-4f0b-8a92-5f8f9ea8f367" />

<img width="691" height="393" alt="image" src="https://github.com/user-attachments/assets/09bfa04e-0e63-4a60-bb8d-13fb75b5d5b7" />

---

## RESULT
The WDM system was successfully simulated using Python. Multiple optical signals with different wavelengths were multiplexed into a single optical channel and separated at the receiver. Channel separation and insertion loss were analyzed.

## Sample Output


## Result 
