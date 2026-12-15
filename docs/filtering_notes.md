# FFT Denoising & SNR Evaluation Notes

## Why Frequency-Domain Filtering?
In the time domain, a true low-frequency sensor signal (`5 Hz` + `12 Hz`) overlaps directly with `50 Hz` power-line hum and broadband random noise. Transforming the signal via the Fast Fourier Transform (`fft`) separates these components by frequency so unwanted bands can be attenuated cleanly before reconstructing the signal with the Inverse FFT (`ifft`).

## Filter Design
* **Sampling Frequency:** `1000 Hz` (`1000` samples over `1 s` via `linspace`).
* **Cutoff Frequency:** `25 Hz` (low-pass logical mask retaining `f <= 25 Hz` and the symmetric high-index mirror `f >= fs - 25 Hz`).
* **Effect:** Removes the `50 Hz` AC hum spike and high-frequency random noise while preserving the `5 Hz` and `12 Hz` signal components.

## Signal-to-Noise Ratio (SNR)
SNR measures signal quality in decibels (dB) using mean-squared error against the known reference signal:

$$\text{SNR (dB)} = 10 \log_{10}\left(\frac{\text{mean}(x_{\text{clean}}^2)}{\text{mean}((x_{\text{measured}} - x_{\text{clean}})^2)}\right)$$

A higher SNR value after filtering confirms that noise power was reduced relative to the true signal.
