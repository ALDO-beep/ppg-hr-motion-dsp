# Wrist PPG heart-rate estimation during exercise

Wrist motion can produce periodic artifacts in photoplethysmography (PPG) at rates close to the true pulse. This project implements a digital signal processing pipeline that uses accelerometer and gyroscope measurements to suppress motion, then tracks heart rate across windows. Chest ECG beat annotations provide the reference for measuring error.

[Start with the evaluation notebook](src/02_motion_cancelling.ipynb) for the implementation, plots, and per-recording results. The [exploratory notebook](src/01_plotting.ipynb) compares walking and running signals and establishes a bandpass-and-peak-detection baseline.

## Results

The tuned tracker averaged **11.25 BPM MAE** across recordings, compared with **26.08 BPM** for taking the strongest spectral peak after NLMS. The subject-held-out evaluation averaged **12.43 BPM**. Cycling at high resistance had the lowest error in all three protocols.

| Evaluation | Recording mean MAE | Recording median MAE | Subject mean MAE | Recordings <5 BPM | Recordings <10 BPM |
| --- | ---: | ---: | ---: | ---: | ---: |
| Tuned | 11.25 | 4.59 | 13.76 | 10/19 | 12/19 |
| LORO | 12.35 | 8.48 | 14.63 | 9/19 | 11/19 |
| LOSO | 12.43 | 8.48 | 14.70 | 9/19 | 11/19 |

All MAEs are in BPM. Recording-level MAE first averages absolute errors over each recording’s windows. The mean, median, and threshold counts then use the 19 recording MAEs. Subject mean MAE averages within each subject first, then gives each of the 8 subjects equal weight.

| Activity | Recordings | Tuned mean MAE | LORO mean MAE | LOSO mean MAE |
| --- | ---: | ---: | ---: | ---: |
| High-resistance cycling | 3 | 2.76 | 2.76 | 2.87 |
| Low-resistance cycling | 5 | 8.54 | 8.54 | 8.80 |
| Running | 5 | 13.68 | 14.29 | 14.29 |
| Walking | 6 | 15.72 | 18.69 | 18.69 |

## Signal processing pipeline

1. **Load and filter.** Read 256 Hz WFDB signals and ECG R-peak annotations. Interpolate missing samples, apply a third-order Butterworth bandpass (0.5–4 Hz) forward and backward to PPG and each IMU axis, then standardize each filtered IMU axis over the recording.
2. **Cancel motion.** Use normalized least mean squares (NLMS) with 48 taps per axis and a step size of 0.005. Six reference axes (three accelerometer and three gyroscope) predict the motion component to subtract from the filtered PPG.
3. **Score candidate rates.** Use 8-second windows with a 2-second hop. Mean-center and Hann-taper each window, then compute power with a 16,384-point real FFT over 45–210 BPM. Rank up to 10 local PPG peaks by power. Sum the three accelerometer-axis spectra to find the strongest motion rate. If that rate is at least 95 BPM, halve it to estimate arm-swing cadence, then form its 1×, 2×, and 3× harmonics.
4. **Track a smooth path.** Dynamic programming (DP) uses a 45–210 BPM grid at 1 BPM resolution. The strongest candidate starts at cost 0, and other candidates cost their zero-based rank. A candidate within 7 BPM of any in-range motion harmonic gets one penalty. Each grid bin starts at a coast cost of 9, and a candidate can lower that cost. Transitions cost `(ΔBPM / 4)²` and disallow steps above 12 BPM between scored windows. Backtracking recovers the minimum-cost path.
5. **Set the motion penalty.** Compute wrist shake as the standard deviation of the magnitude of the unfiltered, interpolated three-axis acceleration across the full recording. The hand-tuned gate uses weight 2 below a shake score of 2.0 and weight 8 at or above it. The gate uses acceleration measurements as its input.

For scoring, ECG-derived rates outside 35–220 BPM are dropped. Each retained window has at least three valid rates, and their mean is the ECG reference for that window.

## Evaluation protocol

**Tuned** applies the fixed hand-tuned gate to every recording. **Leave-one-recording-out (LORO)** fits the gate on all other recordings, which can include the same subject. **Leave-one-subject-out (LOSO)** holds out every recording from one subject together. Each fold fits the shake threshold and two weights using only its training recordings. The fit tries midpoints between distinct neighboring shake scores with at least two recordings on each side and weights from `{0, 2, 4, 6, 8, 10}`. It minimizes mean training recording MAE among valid splits and uses the best single weight if no split is possible.

## Figures

**Motion and signal structure.** Three seconds of wrist signals for walking and running in subject `s3`, with the ECG-derived heart-rate trace for each session.

![Walking and running PPG, motion, and ECG reference for s3](outputs/day1_walk_vs_run.png)

**Time-domain cancellation.** Five seconds of `s3_run` with bandpassed PPG before and after six-axis NLMS.

![Bandpassed PPG before and after six-axis NLMS for s3_run](outputs/day5_s3_run_before_after.png)

**Recording-level errors.** Wrist shake and the tuned threshold on the left. On the right, the strongest NLMS spectrum peak in each window is compared with the tuned DP tracker.

![Wrist shake and heart-rate error across all 19 recordings](outputs/heart_rate_error_summary.png)

## Reproduce the results

1. Clone the repository and install the notebook dependencies. The release was verified with Python 3.10.

   ```bash
   git clone https://github.com/ALDO-beep/ppg-hr-motion-dsp.git
   cd ppg-hr-motion-dsp
   python3.10 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   python -m pip install jupyterlab
   ```

2. Download the ZIP from PhysioNet and put the matching `.hea`, `.dat`, and `.atr` files directly in `data/` at the repository root. The dataset contains 19 recordings across 8 subjects (`s1`–`s6` and `s8`–`s9`, with `s7` absent) covering walking, running, and low- and high-resistance cycling. [PhysioNet Wrist PPG During Exercise v1.0.0](https://physionet.org/content/wrist/1.0.0/)

3. From the repository root, run `jupyter lab`. Open [01_plotting.ipynb](src/01_plotting.ipynb) and [02_motion_cancelling.ipynb](src/02_motion_cancelling.ipynb) and use **Restart Kernel and Run All Cells** in each. The notebooks run independently and write their saved figures to `outputs/`.

## Limitations

- **Offline processing.** The pipeline uses zero-phase filtering, whole-recording IMU scaling and shake, and DP backtracking. Evaluation also selects windows based on the available ECG annotations.
- **Scope of cross-validation.** The folds re-fit only the three shake-gate parameters. The NLMS configuration, spectral settings, and DP constants stay fixed, so LOSO measures how the gate transfers across subjects within this dataset.
- **Small sample and outliers.** Holding out `s1` raises its mean MAE from 3.09 BPM with the tuned gate to 9.57 BPM in LOSO, driven mainly by `s1_walk` (3.35 to 21.14 BPM). Holding out `s6_walk` in LORO yields a fitted threshold of 1.97, compared with 1.63 in most LORO folds. Its error stays at 25.24 BPM. The largest errors are `s2_walk` (44.69 BPM) and `s4_run` (34.19 BPM) across all three protocols.

## Roadmap

- Run a full tracker ablation with no NLMS, accelerometer-only NLMS, and accelerometer-plus-gyroscope NLMS under the same scoring protocol.
- Evaluate on a second dataset to test transfer to daily activities. [PPG-DaLiA](https://archive.ics.uci.edu/dataset/495/ppg-dalia)
- Develop a causal tracker and measure its latency and error against the offline version.
- Prototype streaming PPG and motion on an ESP32 with a MAX30102, an IMU, and Bluetooth Low Energy (BLE).

## License and data credit

Project code is released under the [MIT License](LICENSE). The data and figures derived from it are attributed to Delaram Jarchi and Alexander J. Casson. PhysioNet distributes the dataset under the Open Data Commons Attribution License v1.0. [Original publication](https://doi.org/10.3390/data2010001) · [PhysioNet](https://physionet.org/content/wrist/1.0.0/)
