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

- `Spectrum Analyzer.grc` — Initial version.
- `spectrum_analyser_pluto.grc` — Updated PlutoSDR configuration.

### Experimental Results

We tested our spectrum analyzer using RF remote controls, including car keys and garage door remotes.

During the experiments, we observed:

- RF signals appearing in the spectrum when pressing the remote control buttons.
- Different remote controls transmitting at different frequencies.
- Changes in the waterfall display corresponding to the detected transmissions.

These experiments allowed us to observe real RF signals and understand how the spectrum analyzer and waterfall display can be used to identify transmissions.

**Screenshots:**

![Spectrum analyzer flowgraph in GNU Radio Companion](images/spectrum-analyzer-flowgraph.png)

*The spectrum analyzer flowgraph: a PlutoSDR Source connected to a QT GUI Sink, with sliders for sample rate, frequency and RF gain.*

![Waterfall centred on 433 MHz showing transmissions from two remotes](images/waterfall-433mhz-remotes.png)

*Waterfall display centred on 433 MHz (sample rate 3.84 Msps, RF gain 50). The bursts near 433.77 MHz and 434.42 MHz come from a car key and a garage remote. We did not record which remote produced which burst.*

### Observations

We noticed that adjusting the center frequency was necessary to detect signals from different remote controls.

The waterfall display was particularly useful for visualizing the transmissions and observing their behavior over time.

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

*This section will be updated as the project progresses.*