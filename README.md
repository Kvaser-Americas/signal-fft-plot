# Signal FFT Plot for Kvaser CanKing

**Kvaser Americas · Example extension · Version 1.0.0**

Explore the frequency content of a decoded CAN signal with a live FFT spectrum. Signal FFT Plot displays frequency on the horizontal axis and magnitude on the vertical axis, with configurable FFT size, sample rate, windowing, and DC removal.

[![Download Signal FFT Plot 1.0.0](assets/download-signal-fft-plot.svg)](https://github.com/Kvaser-Americas/signal-fft-plot/releases/download/v1.0.0/canking-signal-fft-plot-1.0.0.tgz)

**Click the green button to download the extension.** Save `canking-signal-fft-plot-1.0.0.tgz` and install it directly in CanKing using the steps below. You do not need to extract it, use Git, or install development tools.

> **Example software — provided as-is**
>
> This extension is provided **as-is, as an example**, without warranty or guaranteed technical support, updates, or bug fixes. You are responsible for evaluating, installing, configuring, testing, and maintaining it, and for determining whether it is suitable for your use. Review its licensing and limitations before use.

## Screenshot

![Signal FFT Plot in Kvaser CanKing, showing the AccelLat signal's magnitude-versus-frequency spectrum with a 512-point FFT, automatic sample rate, Hann window, and DC removal enabled.](assets/signal-fft-plot.png)

*Example spectrum with a displayed sample rate of 348.432 Hz and frequency resolution of 0.681 Hz. The screenshot shows the measurement offline with the previously displayed spectrum.*

## Requirements

- Kvaser CanKing 7 with extension installation and decoded DBC signal support.
- A DBC containing the signal you want to analyze, loaded in the measurement setup.
- The DBC database node connected to the applicable CAN source in CanKing.
- A running measurement with matching CAN traffic and enough signal samples for the selected FFT size.
- Appropriate Kvaser hardware and drivers when connecting to a physical CAN bus.

The screenshot shows CanKing 7.6.1. The included package documentation identifies CanKing API 7.5.1 as the development baseline and describes compatibility handling for CanKing 7.5.1. A minimum supported CanKing version has not been independently verified here.

## Install

1. Click **Download Signal FFT Plot** above and save the `.tgz` file.
2. Open **Kvaser CanKing**.
3. Open the **More (…)** menu and choose **Extensions → Install**.
4. Select `canking-signal-fft-plot-1.0.0.tgz`.
5. Add or open the **Signal FFT Plot** workspace view.
6. Load your DBC in the measurement setup and connect its database node to the applicable CAN source.
7. Select a signal and start the measurement.
8. Allow enough samples to accumulate for the selected FFT size.

Keep the downloaded file in its original `.tgz` format. If the download button is unavailable, this version’s release attachment may not yet be published.

## Features

- **Decoded signal selection:** Select a signal from DBCs loaded in the measurement setup.
- **Live FFT:** Compute a radix-2 FFT using the newest signal samples.
- **Uniform resampling:** Resample timestamped CAN signal values onto a uniform time grid before the transform.
- **Sample-rate options:** Use automatic rate estimation or enter a manual sample rate.
- **FFT sizes:** Choose 128, 256, 512, 1024, or 2048 points.
- **Windowing:** Choose Hann or rectangular windowing.
- **DC removal:** Optionally remove the signal’s DC offset.
- **Magnitude spectrum:** Display an amplitude-corrected, single-sided spectrum with frequency and magnitude axes, grid, and unit labels.
- **Display options:** Adjust font size and hide or show the settings panel.
- **Persistent settings:** Preserve signal and display settings, retain the selected channel across workspace switches, and repaint when the view is restored or resized.

## Quick start

1. Choose your decoded channel from **Signal**.
2. Start with **FFT size: 512**, **Sample rate: Automatic**, and **Window: Hann**.
3. Enable **Remove DC offset** if you want to reduce the contribution from the signal’s mean value.
4. Start the measurement and wait for at least 512 samples of the selected signal.
5. Read the effective sample rate and frequency resolution above the spectrum.
6. Increase the FFT size for finer frequency resolution, or reduce it for a shorter sample window and a more responsive display.
7. Use **Clear samples** to discard the accumulated samples and start collecting again.

## Understanding the spectrum

| Setting or value | Meaning |
| --- | --- |
| Automatic sample rate | Estimates the effective update rate from the median interval between recent signal samples. |
| Manual sample rate | Uses the rate you enter; useful when a fixed frequency scale is needed. Choose a value appropriate to your data. |
| Highest displayed frequency | Half the effective sample rate: the Nyquist frequency. |
| Frequency resolution | Effective sample rate divided by FFT size. |
| FFT sample window | At least the selected FFT-size number of signal samples is needed. Larger sizes take longer to fill and respond more slowly to changes. |

For example, a 512-point FFT at an effective sample rate of approximately 348.432 Hz has a frequency resolution of approximately 0.681 Hz and a highest displayed frequency of approximately 174.216 Hz.

## Troubleshooting and limitations

**No signals available:** Confirm a DBC is loaded and its database node is connected to the correct CAN source.

**No spectrum yet:** Confirm the measurement is running and the selected signal is receiving enough samples. Try a smaller FFT size to shorten the initial wait.

**Frequency scale is unexpected:** Check the effective sample rate. If using manual mode, verify the entered rate against your signal’s actual update timing. Manually entering a higher rate does not create additional measured information.

**Large peak near zero frequency:** Check whether a DC offset or slow variation dominates the signal, and try the DC-removal option.

This is example software for self-service use. Results depend on the DBC decoding, source timestamps, signal update rate, resampling, and selected FFT settings. Validate the spectrum against your own data and measurement requirements; the display alone does not establish measurement accuracy.

## Version 1.0.0

Initial release with live magnitude-versus-frequency plotting, automatic and manual sample rates, multiple FFT sizes, windowing, DC removal, persistent settings, and signal selection that is retained across workspace switches.

## Feedback and product support

Where enabled, use this repository’s **Issues** tab to report problems or suggest improvements. Include your CanKing version, extension version, FFT settings, and steps to reproduce the problem. A response or fix is not guaranteed. Do not include confidential databases, traffic, or customer data in public reports.

For general Kvaser product information, downloads, and support resources, visit [kvaser.com](https://kvaser.com). This does not imply support for this example extension.

## Distribution and licensing

This repository distributes a built CanKing extension package. The supplied package is marked `UNLICENSED` and does not include an open-source license or the original development source project. Public download availability does not itself grant an open-source license. No additional license permissions are granted by this README.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
