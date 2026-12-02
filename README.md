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

## Version 1.0.0

Initial release with live magnitude-versus-frequency plotting, automatic and manual sample rates, multiple FFT sizes, windowing, DC removal, persistent settings, and signal selection that is retained across workspace switches.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
