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

- Study the receiver architecture and reference implementation.
- Set up the required GNU Radio environment.
- Explore packet detection and synchronization.
- Investigate autocorrelation, window size and detection thresholds.
- Perform experiments and document the results.

The first implementation and testing results will be added as the project progresses.

---

## Next Steps

- [ ] Review the main project requirements.
- [ ] Define the initial architecture.
- [ ] Divide tasks between group members.
- [ ] Explore the reference implementation.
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

**Current status:** Preparation for the IEEE 802.11a receiver project.

**Done so far:**

- Added the spectrum analyzer and waterfall screenshots to the Wiki, and replaced the old flowgraphs in the repository with the current version.
- Reviewed the project guide, grading criteria and reference article.
- Installed the `maint-3.10` branches of `gr-ieee802-11` and `gr-foo` on GNU Radio 3.10.12 as the starting point for the 802.11a receiver.
- Tested the installation by running the `wifi_loopback` flowgraph, which needs no radio hardware.

**Planned work:**

- Confirm the project scope and requirements with the lecturer.
- Examine the reference implementation and its dependencies.
- Attempt to execute the receiver in GNU Radio.
- Begin exploring the packet synchronization stages.

**Next milestone:** Obtain initial experimental results and document the receiver setup, tests and observations.

*This section will be updated as the project progresses.*

---

## AI Usage

As required by the course guidelines, we declare our use of AI tools.

| Tool | How it was used |
| --- | --- |
| Claude Code (Claude Opus 5.5) | Reading and summarising the course files; identifying and installing the receiver's dependencies; diagnosing setup problems; drafting and editing Wiki text; committing and pushing Wiki and repository changes |

*This section will be updated whenever AI tools are used for further work.*