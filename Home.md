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
- **Masking:** the capture was passive and included nearby devices and networks, so we masked it with a script before keeping it here. Addresses are replaced by consistent pseudonyms (`02:00:00:00:00:xx`), management frame bodies are removed (including network names), data payloads are zeroed, and capture metadata is replaced. Frame count, order, timing, types and data rates are unchanged.
- **Why Wireshark flags frames:** Wireshark marks 198 frames (197 beacons and 1 action frame) as "Malformed Packet". This comes from our masking, not from the receiver: those frames normally carry fields in their bodies, which we removed. None were flagged in the original capture. Don't draw conclusions from the contents of masked frames.

**Not done yet:** a gain experiment that measures SNR (see the gain section). These over-the-air results are from a single session.

### IEEE 802.11a Receiver — Offline Test with the Provided Recordings

The course provided three recordings of baseband samples from 802.11a signals on Moodle (credit: Valentino Gonçalves). Claude Code ran them through a copy of the receiver's chain with no radio, using threshold 0.56, window 48 and LS channel estimation. These counts are frames that passed the checksum, from one run of each recording:

| Recording | Channel | Length | Frames decoded | 6 Mbps BPSK 1/2 | 12 Mbps QPSK 1/2 | 18 Mbps QPSK 3/4 | 24 Mbps 16-QAM 1/2 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sample 1 | 36 (5180 MHz) | 10 s | 648 | 336 | 17 | 0 | 295 |
| Sample 2 | 6 (2437 MHz) | 10 s | 172 | 88 | 34 | 0 | 50 |
| Sample 3 | 100 (5500 MHz) | 3.56 s | 411 | 6 | 6 | 88 | 311 |

The recordings are too large for this repository, so they are not included. We do not know what equipment or location they came from, and they have no gaps from overflows, so these counts cannot be compared directly with our Pluto results.

### IEEE 802.11a Receiver — Threshold and Window Experiments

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

The script, reproduction instructions and full results are available in the [threshold experiments branch](https://github.com/ninth-n/DigCom/tree/feature/threshold-tests/experiments). We used OpenAI Codex to implement and run the offline sweep, generate the plots and help document the results.

### Modelling the Pluto's Limit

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

**Status: proposal, to be confirmed with the lecturers.**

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

---

## Next Steps

- [ ] Review the main project requirements.
- [ ] Define the initial architecture.
- [ ] Divide tasks between group members.
- [ ] Explore the reference implementation.
- [x] Choose a starting point for the receiver: `gr-ieee802-11` (10/11/2026).
- [ ] Start implementing and testing the next components.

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

*This section will be updated as the project progresses.*

---

## AI Usage

As required by the course guidelines, we declare our use of AI tools.

| Tool | How it was used |
| --- | --- |
| Claude Code (Claude Opus 5.5) | Reading and summarising the course files; identifying and installing the receiver's dependencies; diagnosing setup problems; generating the Pluto flowgraph (`wifi_rx_pluto.grc`); masking the published capture; running and analysing tests (Pluto throughput, real-time Wireshark, frame counts); drafting and editing Wiki and README text; committing and pushing Wiki and repository changes |

*This section will be updated whenever AI tools are used for further work.*