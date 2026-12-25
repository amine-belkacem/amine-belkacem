## Hi, I'm Mohamed Amine Belkacem

I'm in my second Master's at the **University of Lorraine** (Metz, France), in Communicating Electronic Systems. Before that I did a first Master's in **Embedded Systems Electronics** at USTHB, Algiers.

I work where hardware meets software: VHDL on FPGAs, firmware on microcontrollers, and the code that runs AI models on small boards like the Raspberry Pi 5. Most of my repos ask one measurable question and try to answer it honestly, with tests in CI and the scripts that produced every number.

**Looking for a 4 to 6-month end-of-studies internship from March 2027** in FPGA / digital design, embedded systems or embedded AI.

---

### Finished projects

These have a release, passing CI and results I can defend.

| Project | What I did | Stack |
|---|---|---|
| [**int8 NEON inference engine**](https://github.com/amine-belkacem/int8-neon-inference-pi5) | My own int8 inference engine in C for a EuroSAT CNN, then `SDOT` kernels in NEON and a thread pool. It gives the same bytes as the integer reference on all 4,050 test tiles, and classifies a tile in 0.96 ms on a Pi 5: 2.4x faster than ONNX Runtime int8, in 4.8 MB instead of 71 MB. | C · ARM NEON · ONNX Runtime · CMake |
| [**AES-128 side-channel lab**](https://github.com/amine-belkacem/aes128-sidechannel-lab) | An AES-128 core in VHDL, broken by correlation power analysis in 632 simulated traces, then protected three ways and attacked again. First-order masking passes the register-level leakage test but fails at gate level after 8,000 traces of one S-box, because of glitches; domain-oriented masking closes that leak. | VHDL · GHDL · Questa · Python |
| [**FP8 MAC unit**](https://github.com/amine-belkacem/fp8-mac-vhdl) | Multiply-accumulate operator in FP8 (E4M3) for AI inference. Synthesized on a Cyclone IV (about 6 % of the chip), checked with self-checking testbenches. | VHDL · Quartus · Questa · GHDL |
| [**French BPE tokenizer**](https://github.com/amine-belkacem/french-bpe-tokenizer) | Byte-level BPE written from scratch and trained on French Wikipedia. The same text costs 27 % more tokens with GPT-4's tokenizer than with mine (11 % with GPT-4o's). My C99 encoder gives exactly the Python ids and runs at 14 MB/s on a Pi 5, under ASan and UBSan in CI. | Python · C99 · pytest |
| [**Fraud detection under an alert budget**](https://github.com/amine-belkacem/fraud-detection-alert-budget) | Fraud models at 0.17 % prevalence, judged the way a fraud team would: temporal split, alert budget, cost in euros, bootstrap intervals. XGBoost catches 80 % of frauds at 0.1 % false positives; a random split would have overstated PR-AUC by 0.07. | Python · scikit-learn · XGBoost |
| [**Qt6 UART API (PC to FPGA)**](https://github.com/amine-belkacem/qt6-uart-fpga-api) | C++ class for the serial link between a PC and a Basys3 board, tested on the real board and with QTest on virtual serial ports in CI. | C++17 · Qt 6 · CMake |
| [**Connected health monitor**](https://github.com/amine-belkacem/health-monitor-iot) | My first Master's thesis: ECG, SpO2, temperature and air quality from an ESP32 to a Flask/SQLite server on a Pi 5, with a dashboard and a Flutter app. Re-reading the code I found a bug that truncated the ECG to whole volts. | ESP32 · Flask · Flutter |
| [**Face recognition time clock**](https://github.com/amine-belkacem/face-attendance-raspberry-pi) | Webcam attendance on a Raspberry Pi 3 B+ (Haar cascade + KNN) with a Flask enrolment page. I fixed the bugs from my report version and added 16 tests. | Python · OpenCV · Flask |
| [**Home Assistant weather station**](https://github.com/amine-belkacem/home-assistant-weather-station) | The dashboard I wrote in a 10-student IoT lab: ESP32 sensors read through Home Assistant and compared with Open-Meteo. The 13 tests caught one real bug. | JavaScript · Home Assistant · ESP32 |
| [**Smart house solar supply**](https://github.com/amine-belkacem/smart-house-solar-energy) | My part of a group project: the solar chain of an Arduino house model, PV sizing redone in Python and checked against multimeter measurements. | Arduino · Python |

### In progress

Not finished, but these already have published results.

| Project | Measured so far | Stack |
|---|---|---|
| [**Neural 5G receiver, out of distribution**](https://github.com/amine-belkacem/neural-receiver-ood) | A neural OFDM receiver gains 1.35 dB over LS + LMMSE in QPSK on its training channel, but a classical estimator that knows the channel statistics comes within 0.06 dB. It copes best with speed and collapses on long delay spreads. | Sionna · PyTorch |
| [**Parallel SAT solver on FPGA**](https://github.com/amine-belkacem/fpga-walksat-phase-transition) | WalkSAT in VHDL, identical to its C model at every flip and every cycle on 2,000 SATLIB instances. Ten walkers fit in a Cyclone V at 95.6 MHz (Quartus timing, no board): memory is the limit, not logic. | VHDL · cocotb · Quartus · C |
| [**Deep learning vs masked AES**](https://github.com/amine-belkacem/dl-vs-masked-aes) | On the public ASCAD traces, an MLP finds the key byte in 135 traces against 412 for a second-order CPA. With a random time shift, a CNN still needs only 192 to 237 traces, while CPA and the MLP never find it. | PyTorch · NumPy |
| [**Autoranging current profiler**](https://github.com/amine-belkacem/autorange-current-profiler) | A 1 µA to 500 mA HAT for the Raspberry Pi 5 that switches range in 20 to 90 ns. Simulated in ngspice so far, no board yet. | ngspice · Altium · C |
| [**Audio deepfake detection**](https://github.com/amine-belkacem/audio-deepfake-generalization) | wav2vec 2.0 reaches 1.21 % EER on ASVspoof 2019, but 22.4 % on real-world deepfakes; the length of the silence alone already gives 19.6 %. | PyTorch · scikit-learn |
| [**Optimizers in low precision**](https://github.com/amine-belkacem/optimizers-low-precision) | SGD, Momentum, Adam and AdamW from scratch over 600 runs and 6 number formats. Adam fails in every fp16 run because its epsilon rounds to 0. | NumPy · PyTorch |

### Tech stack

- **Digital design / FPGA:** VHDL, testbenches, GHDL, cocotb, Quartus, Questa, Cyclone IV, Basys 3
- **Embedded:** C, C++, ESP32, Arduino, Raspberry Pi, ARM NEON, UART, Linux, PREEMPT_RT
- **Analog / boards:** ngspice, SkyWater 130 nm, Altium
- **AI:** PyTorch, scikit-learn, XGBoost, ONNX Runtime, llama.cpp, int8 quantization
- **Tools:** Python, pytest, Qt 6, CMake, Git, GitHub Actions, Flask, MATLAB

### Languages
English · French · Spanish · Arabic · Kabyle

### Contact
[LinkedIn](https://www.linkedin.com/in/amine-belkacem55/) · [Portfolio](https://amineb.pages.dev)
