# Noisy Signal Denoising & FFT Spectrum Analyzer (MATLAB)

A MATLAB signal-processing script that takes a noisy sensor signal corrupted by **50 Hz power-line hum** and **random noise**, inspects its frequency spectrum using **FFT**, removes noise above `25 Hz` via logical indexing and **IFFT**, and quantifies the cleanup using **Signal-to-Noise Ratio (SNR)**.

## Problem Statement
Real-world sensor signals frequently suffer from AC mains interference (`50 Hz`) and high-frequency electrical noise. Filtering in the frequency domain isolates and removes unwanted frequency components cleanly before returning the signal to the time domain.

## Results Summary
* **Sampling Rate:** `1000 Hz` (`1 s` window, `1000` samples)
* **Filter Cutoff:** `25 Hz` (low-pass mask via `fft` / `ifft`)
* **SNR Before Filtering:** `0.50 dB`
* **SNR After Filtering:** `17.59 dB`
* **SNR Improvement:** `+17.09 dB`

## Visual Output
![FFT Signal Denoising Results](images/fft_denoising_results.png)

## Repository Structure
* `fft_signal_denoiser.m` — Main MATLAB script for signal generation, FFT analysis, filtering, SNR calculation, and plotting.
* `docs/filtering_notes.md` — Notes on frequency-domain filtering and SNR calculation.
* `images/fft_denoising_results.png` — Exported 300-DPI time-domain and frequency-spectrum figure.

## How to Run
1. Open `fft_signal_denoiser.m` in **MATLAB** or **MATLAB Online**.
2. Adjust `hum_50hz`, `random_noise`, or `cutoff` as needed.
3. Run the script to view the Command Window SNR report and generated plots.
