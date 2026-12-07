# OCN-6
# Optical Amplifier (EDFA) Performance Analysis

## Aim: 
To study the gain and noise performance of an Erbium Doped Fiber Amplifier (EDFA) using Python simulation.

## Apparatus/Software Required:
	Python (NumPy) in Google Colab

## Theory:
	EDFA amplifies optical signals in the C band (1530–1565 nm) using stimulated emission.
	Gain depends on wavelength and pump power.
	Noise figure quantifies SNR degradation.

## Formulas:
## Key Equations
## 1. Gain
Amplifier gain:
G=P_out/P_in 

Gain in dB:
G_dB=10〖log⁡〗_10 (P_out/P_in )

________________________________________
## 2. ASE Power
P_ASE=2n_sp (G-1)hνB_o

where:
	n_sp= spontaneous emission factor 
	G= amplifier gain (linear) 
	h= Planck's constant 
	ν= optical frequency 
	B_o= optical bandwidth 
________________________________________
## 3. Noise Figure
Noise Factor:
F=(SNR_in)/(SNR_out )

For EDFA:
F=2n_sp  (G-1)/G

Noise Figure in dB:
NF=10〖log⁡〗_10 (F)

For high-gain EDFAs (G≫1):
NF≈10〖log⁡〗_10 (2n_sp)

Typical commercial EDFAs have:
NF≈4"-" 6" dB"

________________________________________
## Typical Practical Values
Parameter	Typical Value
Pump wavelength	980 nm / 1480 nm
Signal wavelength	1530–1565 nm
Peak gain	25–40 dB
Saturation output power	10–23 dBm
Noise figure	4–6 dB
Fiber length	5–20 m

## Sample Output
   	Graph: Gain spectrum curve peaking near 1550 nm.
<img width="528" height="388" alt="image" src="https://github.com/user-attachments/assets/15e6aaff-d3f3-42d1-aa76-66bb575b6c93" />
<img width="518" height="469" alt="image" src="https://github.com/user-attachments/assets/cce70c57-34f5-4634-a90e-df47c4e45b62" />
<img width="561" height="461" alt="image" src="https://github.com/user-attachments/assets/0f298da2-0dc1-43fd-bab6-0641a5210748" />

## Python Code
```
import numpy as np
import matplotlib.pyplot as plt

# ==================================================
# EXPERIMENT 6: EDFA PERFORMANCE ANALYSIS
# ==================================================

# Constants
h = 6.626e-34
c = 3e8
lambda_s = 1550e-9
nu = c / lambda_s

# Parameters
n_sp = 1.2
B = 50e9
Pin = 1e-6

# ==================================================
# 1. GAIN VS PUMP POWER
# ==================================================

pump_power = np.linspace(0.01, 0.2, 50)

# Same gain model as the lab manual
G_linear = 1 + 50 * (pump_power / (pump_power + 0.05))
G_dB = 10 * np.log10(G_linear)

plt.figure(figsize=(8, 5))
plt.plot(
    pump_power, G_dB,
    color="#6A0DAD",
    linewidth=2.8,
    marker="o",
    markersize=3.5,
    label="EDFA Gain"
)
plt.fill_between(
    pump_power, G_dB,
    color="#B388EB",
    alpha=0.25
)

plt.xlabel("Pump Power (W)", fontsize=12)
plt.ylabel("Gain (dB)", fontsize=12)
plt.title("Gain vs Pump Power", fontsize=15, fontweight="bold")
plt.grid(True, linestyle="--", alpha=0.4)
plt.legend()
plt.tight_layout()


# ==================================================
# 2. EDFA GAIN SPECTRUM
# ==================================================

wavelength = np.linspace(1525, 1565, 100)

# Exact Gaussian gain profile from the lab manual
G_spec = 30 * np.exp(-((wavelength - 1535) / 10)**2)

plt.figure(figsize=(8, 5))
plt.plot(
    wavelength, G_spec,
    color="#0077B6",
    linewidth=3,
    label="EDFA Gain Spectrum"
)
plt.fill_between(
    wavelength, G_spec,
    color="#48CAE4",
    alpha=0.30
)

# Mark the peak of the manual's equation
plt.scatter(
    [1535], [30],
    color="#D00000",
    s=65,
    zorder=5,
    label="Peak Gain"
)

plt.xlabel("Wavelength (nm)", fontsize=12)
plt.ylabel("Gain (dB)", fontsize=12)
plt.title("EDFA Gain Spectrum", fontsize=15, fontweight="bold")
plt.xlim(1525, 1565)
plt.ylim(0, 33)
plt.grid(True, linestyle="--", alpha=0.4)
plt.legend()
plt.tight_layout()


# ==================================================
# 3. NOISE FIGURE VS GAIN
# ==================================================

F = 2 * n_sp * (G_linear - 1) / G_linear
NF_dB = 10 * np.log10(F)

# ASE power calculation from the lab manual
P_ASE = 2 * n_sp * (G_linear - 1) * h * nu * B

plt.figure(figsize=(8, 5))
plt.plot(
    G_dB, NF_dB,
    color="#E76F51",
    linewidth=2.8,
    marker="s",
    markersize=3.5,
    label="Noise Figure"
)
plt.fill_between(
    G_dB, NF_dB,
    color="#F4A261",
    alpha=0.25
)

plt.xlabel("Gain (dB)", fontsize=12)
plt.ylabel("Noise Figure (dB)", fontsize=12)
plt.title("Noise Figure vs Gain", fontsize=15, fontweight="bold")
plt.grid(True, linestyle="--", alpha=0.4)
plt.legend()
plt.tight_layout()


# ==================================================
# DISPLAY ALL THREE GRAPHS
# ==================================================

plt.show()

print("EDFA Performance Analysis completed successfully.")
print("Number of gain values:", len(G_dB))
print("Maximum spectral gain:", round(np.max(G_spec), 2), "dB")
print("Maximum ASE power:", f"{np.max(P_ASE):.3e}", "W")
```

## Output


<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/e4a703e2-5954-47c9-9b23-e0b62ed485a6" />

<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/e6c2bf2a-8f01-4d31-ae4b-9c08a2071a75" />

<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/b78064a2-7d63-424a-a03d-aaf2c80abb1e" />


## Result
Hence got the output and it is verified.
