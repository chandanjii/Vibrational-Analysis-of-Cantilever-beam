# Free-Vibration Analysis of Cantilever Beams Using a Smartphone Accelerometer and FFT

Course project for **Vibrations (ME-312)**. We measure the first natural frequency of aluminium, copper and mild steel cantilever beams using a smartphone accelerometer (phyphox app) and an FFT, then compare the results with Euler-Bernoulli beam theory including Rayleigh's distributed-mass correction.

## Overview

| Item | Detail |
|---|---|
| Beam cross-section | 20 mm × 4 mm |
| Materials | Aluminium, Copper, Mild steel |
| Overhang lengths | 22.0 cm, 25.8 cm, 29.7 cm |
| Tip mass | 200 g (phone only), 302 g, 404 g |
| Total runs | 27 (3 materials × 3 lengths × 3 masses) |
| Sensor | Smartphone tri-axial accelerometer via phyphox |

## Method

1. Clamp the beam at one end in a bench vice and mount the phone at the free tip.
2. Displace the tip about 5 mm, release, and record the free-decay acceleration.
3. Remove the DC offset, apply a Hann window, and compute the FFT. The sampling rate comes from the recorded timestamps.
4. Take the dominant peak as the measured natural frequency.
5. Compare it with the theoretical value:

```
f_n = (1 / 2π) · √( 3EI / ( L³ · (M + 0.236 · m_b) ) )
```

where `I = b·h³/12`, `m_b = ρ·A·L` is the overhang beam mass, and `M` is the tip mass.

## Repository structure

```
.
├── Cantilever.ipynb      # signal processing, FFT peak extraction and plots
├── report/
│   └── Group_2_Vibrations_Project.pdf   # full lab report
├── results/              # frequency vs length / mass plots per material
│   ├── aluminium.png
│   ├── copper.png
│   └── mild_steel.png
├── requirements.txt
└── README.md
```

## How to run

```bash
git clone https://github.com/<your-username>/cantilever-beam-vibration-analysis.git
cd cantilever-beam-vibration-analysis
pip install -r requirements.txt
jupyter notebook Cantilever.ipynb
```

The notebook reads the raw phyphox exports (`.xlsx`, sheet name `Raw Data`) from a folder called `Vibrations project/` next to the notebook. The raw data files are **not included** in this repository, so add your own recordings there (or change `FOLDER` at the top of the notebook).

## Results

Summary from the lab report (Table 6):

| Material | Mean experimental f (Hz) | Mean theoretical f (Hz) | Mean absolute error |
|---|---|---|---|
| Aluminium | 7.86 | 10.81 | 25.77% |
| Copper | 11.60 | 13.01 | 11.41% |
| Mild steel | 8.99 | 17.53 | 48.09% |

Frequency vs length and frequency vs added mass, from the notebook:

![Aluminium](results/aluminium.png)
![Copper](results/copper.png)
![Mild steel](results/mild_steel.png)

### Key observations

- Frequency falls as overhang length or tip mass increases, as the theory predicts.
- Copper agreed best with theory; aluminium was consistently over-predicted.
- Mild steel showed non-monotonic results in places, which points to a wrong spectral peak being picked (table or clamp vibration, or rigid-body sway) rather than the true bending mode.
- Likely error sources: finite clamp stiffness, phone axes not aligned to the beam, the phone not being a true point mass, and compliance in the tape mount.

### Note on the report vs the notebook

The report picks the Z-axis peak from the unfiltered FFT. The notebook picks the axis with the largest vibration and applies a 1–40 Hz band-pass filter before the FFT, so some values, especially for mild steel, differ between the two.

## Possible improvements

- Repeat each configuration three times and average.
- Use a rigid 3D-printed mount so the phone axis lines up with the bending plane.
- Cross-check FFT peaks against cycle counting in the time domain.
- Clamp more rigidly, e.g. onto a heavy isolation table.

## Team

Group 2, ME-312 Vibrations: Keerthana Sri, Arpit Awasthi, Ayush, Hariom Singh Yadav, Chandan Yadav.

Report submitted 25 November 2026.
