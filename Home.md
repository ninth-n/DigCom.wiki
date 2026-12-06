# DigCom

**Digital Communications | M.EEC — FEUP**

---

## About

This repository contains our work for the Digital Communications (CDIG) course.

We are currently exploring Software Defined Radio (SDR), signal processing and spectrum analysis using GNU Radio and the ADALM-Pluto SDR.

## Tools & Technologies

| Tool | Purpose |
| --- | --- |
| GNU Radio | Signal processing and flowgraph development |
| ADALM-Pluto | SDR hardware for signal reception |
| Python | Programming language used by GNU Radio |
| GitHub | Version control and project documentation |

---

## Current Work

### Spectrum Analyzer

Our first task involved setting up a spectrum analyzer using GNU Radio and PlutoSDR.

**What we have done:**

- Configured the PlutoSDR source and connected it to a QT GUI Sink.
- Tested the frequency spectrum and waterfall displays.
- Experimented with center frequency, sample rate and RF gain.

**GNU Radio files:**

- `Spectrum Analyzer.grc` — Spectrum analyzer flowgraph using the PlutoSDR source and a QT GUI Sink. Earlier versions are in the repository's Git history.

### Experimental Results

We tested our spectrum analyzer using RF remote controls, including car keys and garage door remotes.

During the experiments, we observed:

- RF signals appearing in the spectrum when pressing the remote control buttons.
- Different remote controls transmitting at different frequencies.
- Changes in the waterfall display corresponding to the detected transmissions.

These experiments allowed us to observe real RF signals and understand how the spectrum analyzer and waterfall display can be used to identify transmissions.

**Screenshots:**

![Spectrum analyzer flowgraph in GNU Radio Companion](images/spectrum-analyzer-flowgraph.png)

*The spectrum analyzer flowgraph: a PlutoSDR Source connected to a QT GUI Sink.*

![Waterfall centred on 433 MHz showing transmissions from two remotes](images/waterfall-433mhz-remotes.png)

*Waterfall display centred on 433 MHz (sample rate 3.84 Msps, RF gain 50). The bursts near 433.77 MHz and 434.42 MHz come from a car key and a garage remote. We did not record which remote produced which burst.*

### Observations

We noticed that adjusting the center frequency was necessary to detect signals from different remote controls.

The waterfall display was particularly useful for visualizing the transmissions and observing their behavior over time.

### IEEE 802.11a Receiver — Proposed Project

Following the initial SDR experiments with the spectrum analyzer, our next project will focus on the development and analysis of an IEEE 802.11a receiver using GNU Radio.

The main objective is to explore the receiver architecture and understand the different processing stages involved in receiving and decoding OFDM signals.

**Initial objectives:**

- Study the receiver architecture and the reference implementation, which is our starting point (see the status note below).
- Set up the required GNU Radio environment.
- Explore packet detection and synchronization.
- Investigate autocorrelation, window size and detection thresholds.
- Perform experiments and document the results.

The first implementation and testing results will be added as the project progresses.

### IEEE 802.11a Receiver — First Over-the-Air Results

**Status: our starting point.** We chose `gr-ieee802-11` as the starting point for our receiver (decided on 10/11/2026). Our own work builds on it: adapting it to the Pluto, the experiments in this Wiki, and our own additions.

**What is and isn't our work:** the receiver is not our implementation. It is [gr-ieee802-11](https://github.com/bastibl/gr-ieee802-11) by Bastian Bloessl and contributors, with helper blocks from [gr-foo](https://github.com/bastibl/gr-foo), both licensed under the GPL v3 and described in the reference article (Bloessl et al., SRIF '13). Our starting point, `wifi_rx_pluto.grc`, is that project's `wifi_rx.grc` adapted to the ADALM-Pluto. The changes are listed in the repository's README.

![Receiver running on the Pluto on channel 100](images/wifi-rx-pluto-ch100.png)

*The receiver running on the ADALM-Pluto on channel 100 (5500 MHz), with a 20 MHz sample rate, RF gain 50 and LS channel estimation. Top: normalised autocorrelation, here with no frame in the 50 µs shown. Bottom: equalised constellation.*

In the constellation, most points form two clusters around ±1, as expected for BPSK. The scattered points sit near ±0.32 and ±0.95, where 16-QAM levels would fall. Our saved capture below contains many 24 Mbps (16-QAM 1/2) frames, which may explain them, but we have not verified this.

**Decoded frames:** a capture written by the receiver during our run contained 1,917 frames in 119 seconds, read afterwards with `tshark`:

| Frame type | Count |
| --- | --- |
| Block ACK | 442 |
| RTS | 366 |
| CTS | 356 |
| Beacon | 333 |
| QoS Null | 198 |
| ACK | 158 |
| Data | 32 |
| VHT NDP Announcement | 18 |
| QoS Data | 9 |
| Action | 5 |

**Real-time Wireshark:** Claude Code tested this by streaming the receiver's output through a named pipe into `tshark` and a windowless Wireshark. All 421 frames shown by the receiver reached `tshark` in a 20-second test, with a median delay of about 7 ms. We then ran the receiver with Wireshark capturing live from the pipe, and saved the result (below).

**Limitation:** we measured a sustained rate of about 6.5 Msps from our Pluto over USB, against the 20 Msps a Wi-Fi channel needs. The console shows overflows, and frames that fall in the gaps between sample buffers are lost, so these counts are only part of the traffic on the channel.

The Pluto flowgraph can be regenerated from the pinned upstream receiver with the [generation instructions](https://github.com/ninth-n/DigCom/blob/main/experiments/reproduce/README.md#generate-the-pluto-flowgraph).

**Saved Wireshark capture:** [`captures/wifi-rx-pluto-2026-11-03-masked.pcapng`](https://github.com/ninth-n/DigCom/blob/main/captures/wifi-rx-pluto-2026-11-03-masked.pcapng) can be opened in Wireshark. It holds 1,853 frames over 75 seconds, captured live from the receiver through the pipe, then masked for publication. The tables below apply to both the original and the masked file.

| Frame type | Count |
| --- | --- |
| Block ACK | 552 |
| RTS | 368 |
| CTS | 340 |
| QoS Null | 202 |
| Beacon | 197 |
| ACK | 162 |
| VHT NDP Announcement | 18 |
| Data | 8 |
| QoS Data | 5 |
| Action | 1 |

| Data rate | Modulation and coding | Frames |
| --- | --- | --- |
| 6 Mbps | BPSK 1/2 | 1,037 |
| 12 Mbps | QPSK 1/2 | 2 |
| 24 Mbps | 16-QAM 1/2 | 813 |
| 54 Mbps | 64-QAM 3/4 | 1 |

Notes on reading this file:

- **Channel:** Wireshark shows channel 178 for every frame because `gr-foo` hardcodes that value (`wireshark_connector_impl.cc`, line 126), so the file does not record the channel we tuned to.
- **Masking script:** see the [capture masking instructions](https://github.com/ninth-n/DigCom/blob/main/experiments/reproduce/README.md#mask-a-capture) for the reconstructed workflow.
- **Masking:** the capture was passive and included nearby devices and networks, so we masked it with a script before keeping it here. Addresses are replaced by consistent pseudonyms (`02:00:00:00:00:xx`), management frame bodies are removed (including network names), data payloads are zeroed, and capture metadata is replaced. Frame count, order, timing, types and data rates are unchanged.
- **Why Wireshark flags frames:** Wireshark marks 198 frames (197 beacons and 1 action frame) as "Malformed Packet". This comes from our masking, not from the receiver: those frames normally carry fields in their bodies, which we removed. None were flagged in the original capture. Don't draw conclusions from the contents of masked frames.

**Not done yet:** a gain experiment that measures SNR (see the gain section). These over-the-air results are from a single session.

### IEEE 802.11a Receiver — Offline Test with the Provided Recordings

Rerun the frame counts and encoding summary using the [offline baseline instructions](https://github.com/ninth-n/DigCom/blob/main/experiments/reproduce/README.md#offline-results-and-pluto-model).

The course provided three recordings of baseband samples from 802.11a signals on Moodle (credit: Valentino Gonçalves). Claude Code ran them through a copy of the receiver's chain with no radio, using threshold 0.56, window 48 and LS channel estimation. These counts are frames that passed the checksum, from one run of each recording:

| Recording | Channel | Length | Frames decoded | 6 Mbps BPSK 1/2 | 12 Mbps QPSK 1/2 | 18 Mbps QPSK 3/4 | 24 Mbps 16-QAM 1/2 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sample 1 | 36 (5180 MHz) | 10 s | 648 | 336 | 17 | 0 | 295 |
| Sample 2 | 6 (2437 MHz) | 10 s | 172 | 88 | 34 | 0 | 50 |
| Sample 3 | 100 (5500 MHz) | 3.56 s | 411 | 6 | 6 | 88 | 311 |

The recordings are too large for this repository, so they are not included. We do not know what equipment or location they came from, and they have no gaps from overflows, so these counts cannot be compared directly with our Pluto results.

### IEEE 802.11a Receiver — Threshold and Window Experiments

Rerun both parameter sweeps using the [offline sweep instructions](https://github.com/ninth-n/DigCom/blob/main/experiments/reproduce/README.md#offline-results-and-pluto-model).

Claude Code ran these on the provided recordings, so the input is identical each run. Counts are frames that passed the checksum, with LS channel estimation. Repeating the default settings gave identical counts. Gain cannot be tested on recordings.

| Threshold (window 48) | Channel 36 | Channel 6 | Channel 100 |
| --- | --- | --- | --- |
| 0.2 | 60 | 21 | 29 |
| 0.3 | 515 | 130 | 249 |
| 0.4 | 638 | 166 | 411 |
| 0.5 | 644 | 170 | 414 |
| **0.56 (default)** | **648** | **172** | **411** |
| 0.6 | 644 | 173 | 406 |
| 0.7 | 642 | 132 | 405 |
| 0.8, 0.9, 0.95 | 0 | 0 | 0 |

| Window (threshold 0.56) | Channel 36 | Channel 6 | Channel 100 |
| --- | --- | --- | --- |
| 8, 16 | 0 | 0 | 0 |
| 24 | 645 | 164 | 402 |
| 32 | 646 | 171 | 402 |
| **48 (default)** | **648** | **172** | **411** |
| 64 | 644 | 170 | 417 |
| 96 | 648 | 172 | 415 |
| 128 | 649 | 171 | 414 |
| 192 | 648 | 172 | 411 |

**Effect of window size:** The receiver sums correlation over the window length and power over the window length plus 16 samples. Shorter windows reduce the expected plateau for a steady periodic preamble. The follow-up below compares this approximation with the recorded signal.

#### Detection threshold and BPSK constellations

We replayed the three Moodle I/Q recordings on Windows using GNU Radio 3.10.12. For each recording, we tested thresholds of 0.20, 0.40, 0.56, 0.70 and 0.80 while keeping the input samples, sample rate (20 MS/s), correlation window (48 samples) and LS equalizer fixed. All 15 counts of CRC-valid frames matched the threshold sweep above.

To see what changed inside the receiver, we counted the candidate frame starts marked by **WiFi Sync Short** and examined the equalized BPSK symbols. We measured the median distance from each symbol to the nearest ideal BPSK point, −1 or +1. The symbol measurements include frames that may later fail the CRC check.

| Threshold | Candidate starts on channel 36 | CRC-valid frames | Median BPSK distance |
| ---: | ---: | ---: | ---: |
| 0.20 | 262,168 | 60 | 1.052 |
| 0.40 | 5,722 | 638 | 0.519 |
| 0.56 | 4,361 | 648 | 0.238 |
| 0.70 | 3,418 | 642 | 0.207 |
| 0.80 | 0 | 0 | — |

![Equalized BPSK constellations on channel 36 for the five thresholds](images/threshold-bpsk-ch36.png)

On channel 36, lowering the threshold from 0.56 to 0.20 produced about 60 times as many candidate starts, while the number of valid frames fell from 648 to 60. Raising it to 0.70 brought the observed BPSK points slightly closer to their ideal positions, while six fewer frames passed CRC. Since each threshold can select a different set of frames, the distance measures the overall constellation we observed at each setting.

At 0.80, Sync Short marked no candidate starts in any of the three recordings. In the channel 100 autocorrelation example, the metric settles near 0.75 and briefly exceeds it. The ratio 48/64 = 0.75 describes the expected plateau for a periodic preamble with steady power. The brief overshoot shows that it is an approximation.

![Normalized autocorrelation and detection thresholds on channel 100](images/threshold-autocorrelation-ch100.png)

The script, reproduction instructions and full results are available in the [threshold experiment files on main](https://github.com/ninth-n/DigCom/tree/main/experiments). We used OpenAI Codex to implement and run the offline sweep, generate the plots and help document the results.

### Modelling the Pluto's Limit

The [reconstructed model](https://github.com/ninth-n/DigCom/blob/main/experiments/reproduce/README.md#offline-results-and-pluto-model) uses three equally spaced start offsets. The original offsets were not recorded, so individual counts can differ from the table below.

We measured about 6.5 Msps sustained from our Pluto, against the 20 Msps Wi-Fi needs. To estimate the effect, Claude Code cut the recordings the same way: keep one buffer, skip the samples that would pass during its transfer, and join the buffers. This is a **simple model, not a measurement on the radio**: it ignores the Pluto's real buffering, antennas and noise. Each figure is the mean of 3 runs with different start points, as a share of the frames decoded from the full recording:

| Buffer | Continuous stretch | Channel 36 | Channel 6 | Channel 100 |
| --- | --- | --- | --- | --- |
| 32,768 | 1.6 ms | 30.4% | 31.4% | 31.1% |
| 131,072 | 6.6 ms | 31.4% | 32.4% | 32.0% |
| 524,288 (our default) | 26 ms | 32.0% | 31.6% | 32.3% |
| 2,097,152 | 105 ms | 32.5% | 32.9% | 33.0% |

In this model, about a third of frames survive at any buffer size and modulation found in the recordings, so over-the-air frame counts and sequence gaps would mostly reflect the Pluto's limit, not the channel.

**Open question:** 4-6% of the recording samples we checked are exactly zero, in runs of up to 3.9 ms. We do not know why.

### Gain Experiment on the Pluto

Claude Code ran the receiver on channel 100 (5500 MHz) on 10/11/2026, with nothing else using the radio. Each RF gain ran three times for 15 seconds, in a different shuffled order each time. Counts are frames that passed the checksum:

| RF gain (dB) | 0 | 10 | 20 | 30 | 40 | 50 | 60 | 70 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Run 1 | 0 | 2 | 30 | 699 | 989 | 879 | 2,092 | 1,039 |
| Run 2 | 1 | 2 | 10 | 1,157 | 1,101 | 1,584 | 3,215 | 2,971 |
| Run 3 | 1 | 0 | 0 | 211 | 371 | 1,122 | 1,956 | 599 |
| **Median** | **1** | **2** | **10** | **699** | **989** | **1,122** | **2,092** | **1,039** |

What we can conclude:

- **Too little gain loses almost everything:** at 20 dB or less the receiver decodes almost nothing. Between 20 and 30 dB the count jumps by a factor of about 70.
- **60 dB gave the most frames** in all three repeats, but the traffic on the channel varies a lot: the same gain gave counts up to 5 times apart (30 dB: 211 to 1,157). Frame counts alone cannot show finer differences between 30 and 70 dB.
- **An earlier result was wrong:** in a first single run, 70 dB decoded nothing, as in an earlier session. Here it decoded frames in all three repeats. In both runs that gave zero, 70 dB ran straight after 0 dB, so the change of setting may be the cause; we have not tested this.
- No beacons were decoded on channel 100 in these sessions, unlike on 03/11, so the traffic source was probably different.

Measuring the signal-to-noise ratio of each decoded frame would remove the dependence on how much traffic there is. That is one of the goals of the proposed block below.

### Proposed New Block: Frame Analyser

**Status: proposal, still to be confirmed with the lecturers. A first version is built; see the next section.**

**Why:** the reference article notes that its receiver "does not log any SNR values". The current code does estimate, for every decoded frame, the signal-to-noise ratio, the frequency offset and the channel response, but nothing uses them. Our gain experiment also showed that counting frames is not enough, because the amount of traffic changes faster than the effect we want to measure.

**What we checked first:** Claude Code ran the course recordings through the receiver and confirmed that every decoded frame carries this information: encoding, length, SNR (in dB, estimated from the long training sequence), frequency offset (in Hz), a phase value, and the channel response on 52 subcarriers. For example:

| Recording | Encoding | Frames | Median SNR (dB) |
| --- | --- | --- | --- |
| Channel 100 | BPSK 1/2 | 6 | 4.9 |
| Channel 100 | QPSK 3/4 | 88 | 18.0 |
| Channel 100 | 16-QAM 1/2 | 311 | 20.0 |
| Channel 6 | BPSK 1/2 | 88 | 10.6 |
| Channel 6 | 16-QAM 1/2 | 50 | 26.7 |

On channels 100 and 6, higher-rate frames arrive at a higher SNR, as expected if devices adapt their rate to the channel. On channel 36 they do not: BPSK frames there have a median SNR of 28.8 dB and 16-QAM frames 27.9 dB, so this needs checking per channel.

**Core block (what we commit to):** a Python block in our own GNU Radio module, connected to the receiver's decoded-frame output in the same way as Parse MAC. For each frame it reads the encoding, length, SNR, frequency offset and channel response. It never reads addresses or payloads. It:

1. keeps running statistics per encoding (number of frames, median and spread of SNR);
2. writes these numbers to a CSV file for later analysis;
3. shows the channel response across the 52 subcarriers live in GNU Radio Companion;
4. has settings for the reporting interval and log file.

We will test it by checking that its frame counts match Parse MAC and Wireshark, on the recordings (repeatable) and live on the Pluto.

**Extensions (each small, each a result for this Wiki):**

1. **SNR against gain:** repeat the gain experiment measuring SNR per frame, so the result no longer depends on the amount of traffic.
2. **Encoding against SNR:** show at which SNR real devices use each modulation, and compare with our simulation thresholds.
3. **Oscillator accuracy:** convert the frequency offset to parts per million of the carrier. If it comes from oscillator error, it should scale with the carrier frequency between 2.4 GHz and 5 GHz. The recordings show about 9 to 12 ppm.
4. **Channel response and cyclic prefix (stretch goal):** on the recordings, the channel response varies by 10 to 21 dB across subcarriers. Its inverse FFT gives an approximate impulse response, whose length we can compare with the 0.8 µs cyclic prefix.

**Why it stays practical:** Python only, with no changes to the reference receiver's C++ code. It works on the recordings and live, and every step gives a result we can show.

**Relation to existing code:** `gr-ieee802-11` already has an `extract_csi` block that outputs the channel response. Our block differs by computing statistics, logging, plotting and using them in experiments.

### Frame Analyser: First Version

**Status: first version built and tested on the recordings and live on the Pluto. Now also integrated and validated in the Windows recording flowgraph in GNU Radio Companion (see below). Its live counts match Wireshark (see [the live comparison](#frame-analyser-live-comparison-with-wireshark)).**

The block is a Python block (`blocks/frame_analyser.py` with its GNU Radio Companion definition). It connects to Decode MAC's output like Parse MAC, reads only the metadata of each frame (never addresses or payloads), prints SNR statistics per encoding, writes one CSV row per frame and outputs the channel response for a live plot.

**Check:** on the three recordings it counted 648, 172 and 411 frames, exactly the receiver's own counts.

**Live on the Pluto (10/11/2026, channel 100, 15 seconds per setting, 2 runs, Claude Code ran the tests):**

| RF gain (dB) | 20 | 30 | 40 | 50 | 60 | 70 |
| --- | --- | --- | --- | --- | --- | --- |
| Frames, run 1 / run 2 | 551 / 0 | 1,085 / 480 | 1,117 / 921 | 861 / 1,086 | 1,678 / 2,696 | 605 / 727 |
| Median SNR (dB), run 1 / run 2 | 9.3 / — | 19.0 / 9.1 | 12.0 / 10.6 | 9.1 / 11.6 | 13.6 / 12.5 | 11.1 / 9.7 |

The median SNR does not rise with gain. This fits theory: the gain amplifies the signal and the noise together, so the SNR only improves while the receiver's own noise dominates. But with two runs and traffic from changing transmitters, the data are too noisy to show more.

**Results on the recordings (Claude Code ran the analysis):**

- **SNR by encoding:** see the table in the proposal above.
- **Oscillator accuracy:** every frame is within ±20 ppm, the tolerance 802.11 allows each device. The offset in Hz is about twice as large at 5 GHz as at 2.4 GHz while the ppm stay in the same range, as expected if it comes from the oscillators. The recordings contain different transmitters, so this is consistent, not proof.

| Recording | Median offset | Median ppm | 10-90% ppm |
| --- | --- | --- | --- |
| Channel 6 (2437 MHz) | 27.9 kHz | 11.5 | 4.0 to 15.6 |
| Channel 36 (5180 MHz) | 33.7 kHz | 6.5 | -0.2 to 14.6 |
| Channel 100 (5500 MHz) | 50.7 kHz | 9.2 | 8.8 to 9.5 |

- **Channel impulse response against the cyclic prefix:** the inverse FFT of each frame's channel estimate gives its impulse response. The share of energy arriving later than 0.8 µs (the cyclic prefix) after the strongest path is 1.9% (channel 36), 3.2% (channel 6) and 2.8% (channel 100). Measured the same way, an ideal flat channel already gives 1.5% (the 12 empty subcarriers spread energy), and a second path 1 µs late at -6 dB would give about 21%. **So no strong echo arrives after the cyclic prefix in these recordings.** This method cannot resolve delay spreads below a few hundred nanoseconds. On channel 100 a weaker path arrives about 0.2 µs *before* the strongest one.

![Median power delay profile of the three recordings](images/impulse-response.png)

---

### Frame Analyser: GNU Radio Companion Integration on Windows

We integrated the Frame Analyser into `wifi_rx_recording.grc`, a receiver flowgraph for processing the course recordings on Windows.

Decode MAC's `out` message port feeds the Frame Analyser's `frames` port. The analyser counts frames, writes their metadata to CSV and provides the estimated channel response. The interface displays the autocorrelation, constellation and channel response. A display adapter holds the latest channel estimate so the curve remains visible after processing a short recording.

We validated the generated flowgraph on GNU Radio 3.10.12 using Radioconda:

| Recording | Reference frame count | Frame Analyser | CSV data rows |
| --- | ---: | ---: | ---: |
| Channel 36 | 648 | 648 | 648 |
| Channel 6 | 172 | 172 | 172 |
| Channel 100 | 411 | 411 | 411 |

All three recordings reproduced the reference counts. The generated Qt flowgraph was tested with the offscreen backend on all three recordings; channel 36 was also run with a visible Qt interface to check the constellation and channel-response plots.

The tests used 20 MS/s, detection threshold 0.56, correlation window 48, Sync Long length 320 and LS equalization. Recording and CSV paths can be configured without editing the flowgraph. This validation covers the recording flowgraph on Windows.

The integration is available on `main` through [PR #3](https://github.com/ninth-n/DigCom/pull/3). Reproduction instructions are in [WINDOWS.md](https://github.com/ninth-n/DigCom/blob/main/experiments/frame_analyser/WINDOWS.md), including the PowerShell launcher and automated validation command.

---

### Frame Analyser: Live Comparison with Wireshark

**Question:** on the Pluto, does the Frame Analyser see exactly the frames that Wireshark receives? Both are fed by Decode MAC, so they should, but live data is the real test.

**Method:** `wifi_rx_pluto_analyser.grc` sends Decode MAC's output to the Frame Analyser (CSV, one row per frame) and to a Wireshark capture file at the same time. For each run we compared the number of packets in the capture with the number of CSV rows, and then each frame's length, in order. Gain 50 dB, 20 MS/s, 30 seconds per run (Claude Code ran the tests).

**Check on lengths:** a frame in the capture is always 13 bytes longer than in the CSV, because the capture adds a 17-byte radio header and leaves out the 4-byte checksum (FCS) that the Frame Analyser counts. With that constant offset, every frame matched.

| Date | Flowgraph | Channel | Wireshark packets | CSV rows | Lengths match, in order |
| --- | --- | --- | ---: | ---: | --- |
| 24/11 | branch version, fixed locally | 100 | 14,524 | 14,524 | all |
| 24/11 | branch version, fixed locally | 100 | 10,301 | 10,301 | all |
| 24/11 | branch version, fixed locally | 100 | 9,047 | 9,047 | all |
| 24/11 | branch version, fixed locally | 36 | 2,012 | 2,012 | all |
| 24/11 | branch version, fixed locally | 36 | 1,542 | 1,542 | all |
| 24/11 | branch version, fixed locally | 6 | 826 | 826 | all |
| 24/11 | branch version, fixed locally | 11 | 515 | 515 | all |
| 30/11 | `main`, unchanged | 100 | 142 | 142 | all |
| 30/11 | `main`, unchanged | 100 | 218 | 218 | all |
| 30/11 | `main`, unchanged | 100 | 248 | 248 | all |
| 30/11 | `main`, unchanged | 100 | 170 | 170 | all |
| 30/11 | 24/11 version (control) | 100 | 207 | 207 | all |

**Result:** in all 12 runs, on four channels in both bands, the Frame Analyser recorded exactly the frames Wireshark received, with the same lengths in the same order.

**Notes:**

- On 24/11 the flowgraph was still on its branch and crashed at startup, so we ran a copy with the startup fix applied; the same fix is now on `main`. On 30/11 we ran the version on `main` without changes, only passing the Pluto's address (`--pluto-uri ip:192.168.2.1`) because `pluto.local` did not resolve on that computer.
- The counts on channel 100 were much lower on 30/11. The control run with the 24/11 version got the same low count, so the channel was quieter, not the flowgraph losing frames. Live traffic changes from minute to minute (see the gain experiment), so counts from different runs should not be compared with each other.
- These counts are the frames our receiver decoded, not all frames on the air: the Pluto delivers only about a third of the samples (see [Modelling the Pluto's Limit](#modelling-the-plutos-limit)).
- The captures are not published, because they contain the addresses of nearby devices.

---

### Working Through the Receiver

We followed the course guide week by week. The receiver's code has changed since the article, so we answer from the code and point out the differences. Experiments ran on the course recordings (Claude Code ran them; scripts in `experiments/guide/`).

#### Week 1: Parameters and Frame Detection

| Parameter | Value |
| --- | --- |
| Bandwidth, sample rate | 20 MHz, 20 Msps |
| FFT size, subcarrier spacing | 64, 312.5 kHz |
| Subcarriers | 48 data, 4 pilots (-21, -7, +7, +21), 12 unused (DC and the edges) |
| OFDM symbol | 4 µs: 64 samples + 16-sample cyclic prefix |
| Short training sequence | 16 samples × 10 = 8 µs |
| Long training sequence | 32-sample guard + 2 × 64 samples = 8 µs |

The DC subcarrier is unused because receivers have a DC offset; the edge subcarriers leave room for filtering and reduce interference with neighbouring channels.

**Tags:** Sync Short tags each detected frame (`wifi_start`, with the coarse frequency offset), Sync Long tags the first sample of the aligned frame, and the equalizer tags the decoded SIGNAL contents (length, encoding) plus SNR and channel estimate, which Decode MAC passes on as the frame's metadata.

**Figure 2 with different window sizes:** the autocorrelation is averaged over Nwin samples, but the power over Nwin + 16, so the plateau can only reach Nwin/(Nwin+16). With Nwin = 16 it stays below the 0.56 threshold, which is why windows of 8 and 16 decoded nothing. The 0.56 is the receiver's default (`wifi_rx.grc`, set by its author in 2015), not a value we chose; the article's figure uses 0.8. With Nwin = 48 it sits well below the 0.73 plateau, and the threshold sweep above shows 0.4–0.7 all decode well.

![Autocorrelation coefficient of one frame for four window sizes](images/guide-fig2-nwin.png)

| Nwin | 16 | 32 | 48 | 96 |
| --- | --- | --- | --- | --- |
| Plateau measured | 0.49 | 0.65 | 0.73 | 0.84 |
| Nwin/(Nwin+16) | 0.50 | 0.67 | 0.75 | 0.86 |

#### Week 2: OFDM Sync Short

Sync Short acts as a valve: it drops samples until the coefficient stays above the threshold for 3 samples, then passes the next 43,200 samples (540 OFDM symbols) on, correcting the coarse frequency offset. The threshold results are in the threshold section above.

The article says a frame arriving shortly after another is missed. **The current code fixed that in Sync Short:** it keeps watching during copying and starts a new frame after 480 samples. We tested it by putting two real frames from the recording one after the other:

| Gap between the frames | 0-10 µs | 12 µs or more |
| --- | --- | --- |
| First frame | lost | decoded |
| Second frame | decoded | decoded |

The limit now comes from Sync Long (week 3). 802.11 leaves at least 16 µs between a frame and its reply, so normal traffic is decoded, with about 4 µs of margin.

**Cases where it breaks:**

- Threshold above the plateau, or a window of 16 or less: no frames.
- Frequency offset above 625 kHz: the coarse estimate is an angle divided by 16, and an angle can only reach π, which is 625 kHz at 20 Msps. Adding an offset to the recordings confirms it: on channel 100, +600 kHz leaves 8 of 411 frames and +650 kHz none. The limit is not centred on zero because the transmitters already have their own offset (+51 kHz median on channel 100).
- **A narrowband signal:** any narrowband signal resembles itself 16 samples later, so it keeps the autocorrelation high. The channel 100 recording contains one (0.4 MHz wide, 9 MHz from the centre, outside the Wi-Fi subcarriers), during which Sync Short restarts every 481 samples. Adding a constant tone at that frequency to the recordings:

| Tone power above the background | none | 0 dB | 10 dB | 20 dB | 30 dB |
| --- | --- | --- | --- | --- | --- |
| Channel 100 | 411 | 355 | 0 | 0 | 0 |
| Channel 6 | 172 | 165 | 34 | 1 | 0 |

A tone only 10 dB above the background, weaker than the frames and outside their subcarriers, stops all decoding on channel 100. It keeps the coefficient above the threshold 99% of the time, so Sync Short starts a false frame every 481 samples, and after each one it ignores new plateaus for 480 samples, so the real preambles are missed. In the channel 100 recording the real narrowband signal is strong only in the first half second, which is where no frames are decoded; that fits, but we have not proved it is the cause.

#### Week 3: OFDM Sync Long and Frequency Offset

The frequency offset is corrected in two steps: a coarse estimate in Sync Short (from the 16-sample period, equation 4), and a fine one in Sync Long, from the two long training symbols 64 samples apart, which is 4 times more precise but only works for offsets up to ±156 kHz. The equalizer then tracks what remains with the pilots.

**Why the delayed input:** Sync Long first searches 320 samples ahead for the long training sequence. When it knows where the frame starts, those samples have passed, so it reads the frame from a copy of the stream delayed by the same 320 samples.

**Changing it:**

- **Search length (delay changed with it):**

| Search length | 128 | 192 | 224 | 240-320 | 400 | 416 | 432 or more |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Channel 100 | 1 | 6 | 11 | 411-414 | 229 | 231 | receiver stops |
| Channel 6 | 2 | 4 | 42 | 170-173 | 168 | 166 | receiver stops |

  Below 240 samples the long training sequence falls outside the search. Above 320 the delayed output lags further behind, so when the next frame arrives the end of the previous one is cut: with 400, a frame followed by its reply after 16 µs is on the edge, and channel 100 loses 44% of its frames (channel 6 only 2%). Above 417 samples, Sync Long can deadlock the whole flowgraph: Sync Short can mark two frame starts 481 samples apart, and Sync Long needs 63 samples beyond its search, so it can neither finish nor consume samples. We predicted the limit of 417 from the code; 416 works and 432 stops the receiver on both recordings.
- **Delay different from the search length:** frames on channel 100:

| Delay | 300 | 312 | 316 | 318 | 319 | **320** | 321 | 322 | 324 | 328 | 340 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Frames | 0 | 4 | 94 | 304 | 372 | **411** | 333 | 340 | 420 | 379 | 1 |

  A shorter delay starts each symbol late, taking samples from the next one, and fails quickly. A longer delay starts it inside the cyclic prefix, which should be harmless up to 16 samples; 340 (20 samples) fails. We cannot yet explain the changes of 1-2 samples (321 loses 19%, 324 gains 2%); the runs are repeatable.
- **Frequency offset and the sampling clock:** the equalizer assumes the frequency offset comes from the oscillator and uses it to correct the sampling clock too. An artificial offset has no matching clock error, so +500 kHz loses 35% of frames on channel 100. With that correction disabled, ±500 kHz loses nothing.

#### Week 4: Symbol Alignment

Sync Long correlates the input with the known 64-sample long training symbol (equation 6) and looks for two peaks 64 samples apart; the code compares the 4 highest values, the article 3. On a frame from the recording the peaks are at samples 192 and 256, as the preamble structure predicts (160 + 32 and + 64), 12.6 times the median.

![Matched filter output for one frame](images/guide-fig3-matched-filter.png)

- **Why matched filtering here but not for detection:** it costs 64 multiplications per sample instead of 1, and detection runs on all 20 million samples per second while alignment only runs on 320 samples per frame. It is also sensitive to frequency offset, which is corrected first.
- **Why +64 (equation 7):** the last peak marks the *start* of the second long training symbol, which lasts 64 samples; the SIGNAL field starts after it. The code instead keeps both long symbols, because the equalizer uses them to estimate the channel.
- **Stream to Vector** groups each 64 samples (one OFDM symbol, cyclic prefix already removed) into a vector for the FFT.

#### Week 5: Phase Offset Correction

Small residual frequency and sampling-clock errors rotate the constellation more with every symbol. The equalizer corrects each symbol with the 4 pilots, whose values are known: it removes their common phase from all subcarriers, and a phase that grows with the subcarrier index for the sampling clock, learned from how the pilots change between symbols. The article mentions a linear regression; the code uses this model instead.

#### Week 6: Equalizer and SIGNAL Field

The equalizer estimates the channel on each subcarrier from the two long training symbols (and the SNR from their difference), corrects the phase, divides each subcarrier by the channel, removes the DC, guard and pilot subcarriers (64 → 48) and decides the bits. It also decodes the SIGNAL field.

The article limits the receiver to BPSK and QPSK because the old equalizer assumed the shape of the channel instead of measuring it. **The current code measures it**, and decodes 16-QAM frames in all three recordings (656 in total). No 64-QAM frames appear in the recordings.

The SIGNAL field is always sent with BPSK at rate 1/2, so any receiver can decode it first: 24 bits with the rate (4), length in bytes (12), a parity bit and 6 tail bits. With the length and rate the receiver knows how many symbols follow, so the frame is delimited by the preamble and the length, and checked by its CRC.

#### Week 7: Decoding the Payload

Decode MAC collects all the frame's symbols (48 points each), turns the decisions into bits, deinterleaves, decodes the convolutional code (Viterbi), descrambles and checks the CRC. It works on whole OFDM symbols because interleaving is defined per symbol, and on whole frames because the decoder needs the full coded sequence. The code makes hard decisions; the article mentions soft bits.

- **Deinterleaving** undoes the transmitter's spreading of neighbouring bits across distant subcarriers, so a fade on a few subcarriers (we measured dips of up to 21 dB on channel 100) causes scattered errors that the decoder can correct.
- **Scrambling** with a 7-bit shift register avoids long runs of identical bits. The receiver recovers the scrambler's initial state because the first 7 bits of the SERVICE field are always zero before scrambling: the received bits are the scrambler's state.

#### Week 8: Decoding and a Real Access Point

The Viterbi decoder handles the standard's convolutional code (constraint length 7); rates 2/3 and 3/4 are made by deleting bits, which the decoder reinserts as unknown before decoding. We decoded real access points over the air on 03/11, including beacons, and streamed the frames into Wireshark in real time (see [the over-the-air section](#ieee-80211a-receiver--first-over-the-air-results)).

### Receiver Flowchart: What We Can Change

The receiver's blocks, from the radio to Wireshark and the Frame Analyser. The rounded boxes are the values we can change, pointing at the block they affect. The table below gives each value's default and what we measured when we changed it; the next section explains why the defaults are what they are.

```mermaid
flowchart TD
    SRC["Input: Pluto live, or a recording at 20 MS/s"]
    DET["Frame detection: autocorrelation with lag 16, divided by power"]
    SS["OFDM Sync Short: coarse frequency offset, marks the frame start"]
    SL["OFDM Sync Long: fine frequency offset, symbol alignment"]
    FFT["Stream to Vector and FFT of 64"]
    EQ["OFDM Equalize Symbols: channel estimate and pilots"]
    SIG["OFDM Decode Signal: rate and length"]
    MAC["OFDM Decode MAC: demodulate, deinterleave, Viterbi, descramble, CRC"]
    WS["Wireshark, in real time"]
    FA["Frame Analyser, our block: statistics, CSV, channel response"]

    SRC --> DET --> SS --> SL --> FFT --> EQ --> SIG --> MAC
    MAC --> WS
    MAC --> FA

    P1(["Gain"]) -.-> SRC
    P2(["Buffer size"]) -.-> SRC
    P3(["Window Nwin"]) -.-> DET
    P4(["Threshold"]) -.-> SS
    P5(["sync_length and delay"]) -.-> SL
    P6(["Equalizer"]) -.-> EQ
```

| Value | Default | What happens when we change it |
| --- | --- | --- |
| **Gain** (Pluto) | 50 dB | 0 to 20 dB: almost nothing decodes (medians of 1 to 10 frames). 30 to 60 dB: more frames, the most at 60 (median 2,092). 70 dB: fewer again (1,039). Live traffic is bursty, so we used three shuffled repeats. See [the gain experiment](#gain-experiment-on-the-pluto). |
| **Buffer size** (Pluto) | 524,288 | Little effect: the Pluto delivers about 6.5 of the 20 MS/s needed, so about 32% of frames survive at any buffer size. See [the Pluto's limit](#modelling-the-plutos-limit). |
| **Window Nwin** | 48 | The plateau can only reach Nwin/(Nwin+16). With 8 or 16 it stays below the threshold: **zero frames**. 32 to 96 work. See [the window experiments](#ieee-80211a-receiver--threshold-and-window-experiments). |
| **Threshold** | 0.56 | 0.4 to 0.6: about the same count (channel 36: 638 to 648). 0.7: still fine on channels 36 and 100, but channel 6 drops from 172 to 132. 0.2: noise triggers, valid frames fall to 60 on channel 36. 0.8: above the 0.75 plateau, **zero frames**. See [the threshold experiments](#ieee-80211a-receiver--threshold-and-window-experiments). |
| **sync_length** (delay changed with it) | 320 | Below 224: the long training peaks are missed (1 to 11 frames). 240 to 320: best (411 to 414 on channel 100). 400 to 416: a frame followed closely by another is lost. 432 and above: **the receiver stops**. See [week 3](#week-3-ofdm-sync-long-and-frequency-offset). |
| **Delay different from sync_length** | 320 | 20 samples shorter: zero frames. 20 longer: one frame. Even one sample off costs up to 19%. See [week 3](#week-3-ofdm-sync-long-and-frequency-offset). |
| **Equalizer** | LS | The code has four (LS, LMS, linear comb, STA). With LS, 16-QAM frames decode too, unlike the article's BPSK/QPSK-only limit. We have not compared the four. See [week 6](#week-6-equalizer-and-signal-field). |
| *Conditions outside the receiver* | | A frequency offset above ±625 kHz: zero frames. A narrowband tone 10 dB over the noise at +9 MHz: zero frames on channel 100. See [week 2](#week-2-ofdm-sync-short). |

### Why the Key Values Are What They Are

Some values are fixed by the 802.11a standard, some were chosen by the receiver's author, and some by us. The author's commits rarely give a reason, so where we explain a value ourselves we say so, and point to the experiment that tests it.

**Fixed by the standard (20 MHz channel):**

| Value | Why |
| --- | --- |
| Sample rate 20 Msps | One sample per 50 ns covers the 20 MHz channel. The receiver's example defaults to 10 Msps, which is for 802.11p (car-to-car), so we changed it. |
| FFT of 64, cyclic prefix of 16 | 64 subcarriers 312.5 kHz apart fill 20 MHz; the 16-sample (0.8 µs) prefix absorbs echoes. An OFDM symbol is therefore 80 samples (4 µs). |
| Delay of 16 in frame detection | The short training symbol repeats every 16 samples (0.8 µs), ten times (160 samples). Comparing the signal with itself 16 samples earlier gives a high autocorrelation only during this part of the preamble. |

**Chosen by the receiver's author:**

| Value | Where it comes from | Why it works (our explanation) |
| --- | --- | --- |
| Threshold 0.56 | `wifi_rx.grc`, set in 2015 ("set sensitivity to 0.56"). Before that the flowgraphs used 0.60, and one wrote it as `0.85 * 0.75`. | The detection metric can only reach Nwin/(Nwin+16) = 0.75 at window 48 (we measured 0.73). The old `0.85 * 0.75` shows the author choosing a fraction of that plateau, and 0.56 is 0.75 × 0.75, though the commit doesn't say so. It sits well below the plateau, so real preambles cross it even when the signal is noisy, and well above noise. Our threshold sweep shows 0.4 to 0.6 give almost the same counts, 0.2 lets noise through (60 valid frames instead of 648 on channel 36), and 0.8 is above the plateau, so nothing is detected. |
| Window Nwin 48 | In the code since the first version (2013), no reason given. | 48 samples is three short training symbols. A larger window raises the plateau (Nwin/(Nwin+16)) and averages out more noise, but the plateau is only reached while the whole window, Nwin + 16 samples, is inside the 160-sample short preamble: about 100 samples at 48. Windows of 8 and 16 decoded nothing because their plateau (at most 0.33 and 0.50) never reaches 0.56. |
| Power window Nwin + 16 | Moving average of length `window_size + 16` in `wifi_rx.grc`. | The autocorrelation multiplies each sample with the one 16 earlier, so over Nwin products it touches Nwin + 16 samples; the power is averaged over all of them. This is why the plateau is below 1, and it differs from equation 2 in the article. |
| Plateau of 3 samples | `min_plateau` = 2 (the third sample above the threshold starts a frame). | A single sample above the threshold can be noise; requiring three in a row ignores short spikes. |
| sync_length 320 | In the code since the first version (2013). | 320 samples is the whole preamble (short and long training). We found the long training peaks 150 to 220 samples after the frame start, so the search must be at least that long: 240 to 320 decode best. Above about 417 the receiver stops completely (see week 3). |
| Delay before Sync Long = sync_length | `wifi_rx.grc` uses the same variable for both. | Sync Long searches `sync_length` samples ahead, then needs those same samples again to cut out the symbols. Being off by even one sample costs up to 19% of frames on channel 100 (see week 3). |
| `MIN_GAP` 480 samples | `sync_short.cc`, added in 2015 when Sync Short learned to detect a new frame while still passing on the previous one (first 800, now 480). | A new detection within 480 samples (24 µs) of the last is ignored, so the same preamble cannot start a frame twice. The cost is that a strong narrowband signal, which keeps the metric high, blocks real frames (see week 2), and it limits sync_length to about 417. |
| `MAX_SAMPLES` 540 × 80 | `sync_short.cc`, since the first version. | 540 OFDM symbols (2.16 ms). At the slowest rate (6 Mbps, 24 data bits per symbol) that is enough for a frame of about 1,600 bytes, above the usual 1,500-byte maximum. Longer frames are cut off. |
| LS equalizer | Default of the equalizer chooser in `wifi_rx.grc`. | The simplest of the four: it estimates each subcarrier from the long training symbols. It also decodes 16-QAM frames in the recordings. We have not compared the four. |

**Chosen by us (Pluto):**

| Value | Why |
| --- | --- |
| Gain 50 dB | Picked on 03/11 for the first over-the-air test, before the gain experiment. The experiment later showed 40 to 60 dB all work (medians 989 to 2,092 frames), with the most at 60; below 30 dB almost nothing decodes, and 70 dB gives fewer again. |
| Buffer 524,288 samples | The Pluto delivers only about 6.5 of the 20 Msps needed, so samples are lost between buffers. A larger buffer gives longer unbroken stretches, but our model shows about 32% of frames survive at any buffer size, and the live tests showed no clear difference. |

---

## Next Steps

- [x] Review the main project requirements, the grading criteria and the reference article (03/11/2026).
- [x] Explore the reference implementation: install `gr-ieee802-11` and run its loopback example (03/11/2026).
- [x] Define the initial architecture: the `gr-ieee802-11` receiver chain adapted to the Pluto (03/11/2026), with the Frame Analyser fed by Decode MAC (10/11/2026).
- [x] Divide tasks between group members: Linux, the Pluto and the course guide on one side; Windows and Companion integration on the other.
- [x] Choose a starting point for the receiver: `gr-ieee802-11` (10/11/2026).
- [x] Decode frames over the air and stream them into Wireshark in real time (03/11/2026).
- [x] Decode the course recordings (04/11/2026).
- [x] Vary the threshold and the window on the recordings (04/11 and 07/11/2026).
- [x] Vary the gain on the Pluto, with repeats (10/11/2026).
- [x] Build the new block, the Frame Analyser, and check it against the receiver's counts (17/11/2026).
- [x] Integrate the Frame Analyser in GNU Radio Companion on Windows (18/11/2026).
- [x] Work through the course guide, weeks 1 to 8 (17/11 and 24/11/2026).
- [x] Compare the Frame Analyser with Wireshark live on the Pluto (24/11 and 30/11/2026).
- [x] Explain the receiver's key values and draw the flowchart of what we can change (30/11/2026).
- [x] Prepare the demonstration (06/12/2026).
- [ ] Give the demonstration (07/12 to 09/12/2026).

---

## Weekly Progress

### Week of 19/10/2026

- Created the initial project Wiki.
- Reviewed the existing GNU Radio flowgraphs.
- Preparing the next development stage.

### Week of 26/10/2026

- No classes and no project work this week.

### Week of 02/11/2026

**Current status (end of week):** The reference receiver runs on the Pluto and decodes frames over the air, and the threshold and window experiments are done.

**Done so far:**

- Added the spectrum analyzer and waterfall screenshots to the Wiki, and replaced the old flowgraphs in the repository with the current version.
- Reviewed the project guide, grading criteria and reference article.
- Installed the `maint-3.10` branches of `gr-ieee802-11` and `gr-foo` on GNU Radio 3.10.12 as a temporary starting point for the 802.11a receiver, pending a decision to keep or replace it.
- Tested the installation by running the `wifi_loopback` flowgraph, which needs no radio hardware.
- Adapted the receiver to the Pluto, and decoded frames over the air. Claude Code tested streaming the frames into Wireshark in real time.
- Added the third-party modules to the repository as submodules, with credits.
- Ran the course's recordings through the receiver offline (Claude Code ran the tests).
- Ran threshold and window experiments on the recordings, and modelled the Pluto's limit (Claude Code ran the tests).
- Repeated the threshold experiments on Windows and analysed BPSK constellations and candidate frame starts (see the threshold section).

**Planned work:**

- Confirm the project scope and requirements with the lecturer.
- Examine the reference implementation and its dependencies.
- Ask the lecturers whether a receiver will be provided, then decide whether to keep or replace the interim one.
- Begin exploring the packet synchronization stages.

**Next milestone:** Run the gain experiment on the Pluto and document the results.

### Week of 09/11/2026

**Current status:** We chose `gr-ieee802-11` as our starting point and started the gain experiment.

**Done so far:**

- Chose `gr-ieee802-11` as the starting point for our receiver.
- Opened [issue #1](https://github.com/ninth-n/DigCom/issues/1): code and results described in this Wiki that are not yet on `main`.
- Ran a gain experiment on the Pluto with three repeats (Claude Code ran the tests); see the gain section.
- Proposed a new block, the Frame Analyser, and checked that the data it needs is available; see the proposal.

**Next milestone:** Confirm the new block with the lecturers and build its first version.

### Week of 16/11/2026

**Current status:** the Frame Analyser's first version works on the recordings and live on the Pluto, and we answered the course guide's questions for weeks 1 to 6.

**Done so far:**

- Built the Frame Analyser and checked its counts against the receiver; added oscillator accuracy and impulse response results.
- Worked through the course guide with experiments on the recordings (Claude Code ran them): window size, close frames, frequency offset, a narrowband tone, Sync Long's search length and delay, matched filter.
- Found that the article's limitation on close frames was fixed in Sync Short and now comes from Sync Long, and that a search length above about 417 samples can stop the receiver.

**Next milestone:** connect the Frame Analyser in our receiver flowgraph, compare its live counts with Wireshark, and work through weeks 7 and 8 of the guide.

### Week of 23/11/2026

**Current status:** we answered the course guide's questions for all eight weeks, and the earlier scripts and the Frame Analyser's Windows integration are on `main`.

**Done so far:**

- Added weeks 7 and 8 of the guide: decoding the payload (deinterleaving, scrambling, Viterbi decoding).
- Merged the threshold tests and the Frame Analyser's integration in GNU Radio Companion on Windows (pull requests #2 and #3), and closed [issue #1](https://github.com/ninth-n/DigCom/issues/1) by adding the earlier receiver scripts to `main`.
- Prepared a flowgraph to compare the Frame Analyser's live counts on the Pluto with Wireshark (`wifi_rx_pluto_analyser.grc`), and fixed its startup crash: its two file-path settings shared the same command-line option. It is on `main`.
- Confirmed with the lecturers that the course recordings are the files the receiver must work with, and that a flowchart is expected at the demonstration, showing which values we can change and what happens.

**Next milestone:** publish the Frame Analyser's comparison with Wireshark, and prepare the demonstration.

### Week of 30/11/2026

**Current status:** the Wiki now explains where the receiver's key values come from, and the Frame Analyser matches Wireshark live on the Pluto. This is the last week before the repository closes on 06/12 (moved from 04/12).

**Done so far:**

- Added [Why the Key Values Are What They Are](#why-the-key-values-are-what-they-are): which values the standard fixes, which the receiver's author chose (with the history of the 0.56 threshold), and which we chose, each linked to the experiment that tests it.
- Added [a flowchart of the receiver](#receiver-flowchart-what-we-can-change), showing which values we can change and what we measured when we changed them.
- Compared the Frame Analyser with Wireshark live on the Pluto, including the flowgraph on `main`: in all 12 runs both recorded the same frames, with the same lengths in the same order. See [the live comparison](#frame-analyser-live-comparison-with-wireshark).
- Brought the Next Steps checklist up to date.
- Checked and updated the [AI Usage](#ai-usage) section: both tools' entries now cover all the work so far (02/12/2026).
- Added a demo helper, `demo.py`, for Linux and Windows: it checks the setup, opens the recording and live receivers in GNU Radio Companion so values can be changed during the demonstration, shows the live frames in Wireshark in real time, and reruns the threshold, window and Sync Long comparisons on a recording. Tested on Linux, including live on the Pluto; the Windows test is pending (06/12/2026).
- Brought the repository's README up to date with all the files now on `main` (06/12/2026).

**Planned work:**

- Prepare the demonstration.

**Next milestone:** demonstration (07/12 to 09/12).

*This section will be updated as the project progresses.*

---

## AI Usage

As required by the course guidelines, we declare our use of AI tools.

| Tool | How it was used |
| --- | --- |
| Claude Code (Claude Opus 5.5) | Reading and summarising the course files; identifying and installing the receiver's dependencies; diagnosing setup problems; generating the Pluto flowgraph (`wifi_rx_pluto.grc`); masking the published capture; running and analysing tests (Pluto throughput, real-time Wireshark, frame counts, live Frame Analyser output compared with Wireshark); writing and running the Frame Analyser prototype and the course-guide experiments, and analysing their results; drafting answers to the course guide; tracing the origin of the receiver's key values in the `gr-ieee802-11` history; drafting the receiver flowchart; planning the demonstration and writing and testing the demo helper (`demo.py`); reviewing and re-running the teammate's pull requests and drafting review comments; drafting messages to the teammate; drafting and editing Wiki and README text; committing and pushing Wiki and repository changes, and posting PR comments and approvals at Nuno's request |
| ChatGPT / OpenAI Codex | Implementing and running the offline detection-threshold sweep, generating the BPSK constellation and autocorrelation plots, and documenting the results; integrating the Frame Analyser into the Windows recording flowgraph, correcting the channel-response display, and checking the frame counts and CSV output on all three course recordings; reconstructing the scripts for the earlier receiver experiments and writing reproduction instructions; preparing the live Pluto flowgraph, fixing its startup and output path settings, and verifying CSV and PCAP output on Windows with a simulated Pluto; assisting with repository changes and publishing approved Wiki updates. |

*This section will be updated whenever AI tools are used for further work.*