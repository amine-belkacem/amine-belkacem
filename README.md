## Hi, I'm Mohamed Amine Belkacem

I'm in my second Master's at the **University of Lorraine** (Metz, France), in Communicating Electronic Systems. Before that I did a first Master's in **Embedded Systems Electronics** at USTHB, Algiers.

I work where hardware meets software: VHDL on FPGAs, firmware on microcontrollers, and the code that runs AI models on small boards like the Raspberry Pi 5. Most of my repos ask one measurable question and try to answer it honestly, with tests in CI and the scripts that produced every number.

**Looking for a 4 to 6-month end-of-studies internship from March 2027** in FPGA / digital design, embedded systems or embedded AI (France, Germany or Luxembourg).

---

### Finished projects

These have a release, passing CI and results I can defend.

| Project | What I did | Stack |
|---|---|---|
| [**FP8 MAC unit**](https://github.com/amine-belkacem/fp8-mac-vhdl) | Multiply-accumulate operator in FP8 (E4M3) for AI inference. Synthesized on a Cyclone IV (about 6 % of the chip), checked with self-checking testbenches. | VHDL · Quartus · Questa · GHDL |
| [**French BPE tokenizer**](https://github.com/amine-belkacem/french-bpe-tokenizer) | Byte-level BPE written from scratch and trained on French Wikipedia. The same text costs 27 % more tokens with GPT-4's tokenizer than with mine (11 % with GPT-4o's). My C99 encoder gives exactly the Python ids and runs at 14 MB/s on a Pi 5, under ASan and UBSan in CI. | Python · C99 · pytest |
| [**Fraud detection under an alert budget**](https://github.com/amine-belkacem/fraud-detection-alert-budget) | Fraud models at 0.17 % prevalence, judged the way a fraud team would: temporal split, alert budget, cost in euros, bootstrap intervals. XGBoost catches 80 % of frauds at 0.1 % false positives; a random split would have overstated PR-AUC by 0.07. | Python · scikit-learn · XGBoost |
| [**Qt6 UART API (PC to FPGA)**](https://github.com/amine-belkacem/qt6-uart-fpga-api) | C++ class for the serial link between a PC and a Basys3 board, tested on the real board and with QTest on virtual serial ports in CI. | C++17 · Qt 6 · CMake |
| [**Connected health monitor**](https://github.com/amine-belkacem/health-monitor-iot) | My first Master's thesis: ECG, SpO2, temperature and air quality from an ESP32 to a Flask/SQLite server on a Pi 5, with a dashboard and a Flutter app. Re-reading the code I found a bug that truncated the ECG to whole volts. | ESP32 · Flask · Flutter |
| [**Face recognition time clock**](https://github.com/amine-belkacem/face-attendance-raspberry-pi) | Webcam attendance on a Raspberry Pi 3 B+ (Haar cascade + KNN) with a Flask enrolment page. I fixed the bugs from my report version and added 16 tests. | Python · OpenCV · Flask |
| [**Home Assistant weather station**](https://github.com/amine-belkacem/home-assistant-weather-station) | The dashboard I wrote in a 10-student IoT lab: ESP32 sensors read through Home Assistant and compared with Open-Meteo. The 13 tests caught one real bug. | JavaScript · Home Assistant · ESP32 |
| [**Smart house solar supply**](https://github.com/amine-belkacem/smart-house-solar-energy) | My part of a group project: the solar chain of an Arduino house model, PV sizing redone in Python and checked against multimeter measurements. | Arduino · Python |

### Ongoing work

Each of these repos is public from its first milestone, with a plan, tests and CI. The README of each one says exactly where it stands; no result is shown before it is measured.

**Hardware security**
- [aes128-sidechannel-lab](https://github.com/amine-belkacem/aes128-sidechannel-lab): AES-128 in VHDL, broken by correlation power analysis on simulated traces, then protected (hiding, masking, DOM) and measured again.
- [dl-vs-masked-aes](https://github.com/amine-belkacem/dl-vs-masked-aes): higher-order CPA, templates and neural networks against masked AES (ASCAD).
- [mlkem-leakage-lab](https://github.com/amine-belkacem/mlkem-leakage-lab): which parts of ML-KEM (FIPS 203) leak on a Raspberry Pi 5, and what protection costs.

**FPGA and analog / board design**
- [fpga-walksat-phase-transition](https://github.com/amine-belkacem/fpga-walksat-phase-transition): parallel WalkSAT solver in VHDL and a study of the 3-SAT phase transition (cocotb, GHDL, Quartus).
- [autorange-current-profiler](https://github.com/amine-belkacem/autorange-current-profiler): 1 uA to 500 mA autoranging current profiler HAT for the Pi 5, simulated in ngspice and routed in Altium.
- [sky130-opamp-sizing-bench](https://github.com/amine-belkacem/sky130-opamp-sizing-bench): op-amp sizing optimisers compared at equal budget on SkyWater 130 nm, with corner and Monte Carlo yield.
- [analog-imc-error-budget](https://github.com/amine-belkacem/analog-imc-error-budget): crossbar simulator and error budget for analog in-memory inference.

**Embedded AI on small hardware**
- [llm-below-2-bits-pi5](https://github.com/amine-belkacem/llm-below-2-bits-pi5): which capabilities of small LLMs break first below 2 bits per weight, on a Pi 5.
- [pi5-llm-quant-map](https://github.com/amine-belkacem/pi5-llm-quant-map): what quantization costs in speed, memory, perplexity and heat with llama.cpp on a Pi 5.
- [int8-neon-inference-pi5](https://github.com/amine-belkacem/int8-neon-inference-pi5): my own int8 C/NEON inference engine against ONNX Runtime on a Pi 5.
- [kws-attention-256k](https://github.com/amine-belkacem/kws-attention-256k): which attention variants still fit keyword spotting under 256 KiB of RAM, in one int8 C runtime.
- [eurosat-onboard-transfer](https://github.com/amine-belkacem/eurosat-onboard-transfer): transfer learning for onboard satellite image triage, accuracy vs labels vs compute.
- [spam-classic-vs-transformer-edge](https://github.com/amine-belkacem/spam-classic-vs-transformer-edge): when TF-IDF + logistic regression is enough compared with DistilBERT, from PC to Pi 5.
- [lunarlander-dqn-vs-ppo](https://github.com/amine-belkacem/lunarlander-dqn-vs-ppo): DQN vs PPO over 10 seeds, robustness, int8 inference on a Pi 5.
- [optimizers-low-precision](https://github.com/amine-belkacem/optimizers-low-precision): SGD, Adam and AdamW from scratch in NumPy, studied in fp16, bf16 and fixed point.

**Industrial control**
- [softplc-pi5-determinism](https://github.com/amine-belkacem/softplc-pi5-determinism): a virtual bottling line on OpenPLC, and its scan-cycle jitter with and without PREEMPT_RT.
- [plc-drift-twin](https://github.com/amine-belkacem/plc-drift-twin): a digital twin of that line that detects drift next to the soft-PLC.

**Machine learning studies**
- [audio-deepfake-generalization](https://github.com/amine-belkacem/audio-deepfake-generalization): LFCC vs wav2vec 2.0 for spotting fake voices, on generators never seen in training.
- [rppg-skin-tone-fairness](https://github.com/amine-belkacem/rppg-skin-tone-fairness): how much camera-based heart rate degrades on darker skin, and which fixes close the gap.
- [dp-federated-hospitals](https://github.com/amine-belkacem/dp-federated-hospitals): federated learning with differential privacy over 20 simulated hospitals.
- [neural-receiver-ood](https://github.com/amine-belkacem/neural-receiver-ood): does a neural OFDM receiver keep its edge on channels it never saw? (Sionna)
- [turbulence-superres-physics](https://github.com/amine-belkacem/turbulence-superres-physics): classical, learned and physics-constrained super-resolution of 2D turbulence.

---

### Tech stack

- **Digital design / FPGA:** VHDL, testbenches, GHDL, cocotb, Quartus, Questa, Cyclone IV, Basys 3
- **Embedded:** C, C++, ESP32, Arduino, Raspberry Pi, ARM NEON, UART, Linux, PREEMPT_RT
- **Analog / boards:** ngspice, SkyWater 130 nm, Altium
- **AI:** PyTorch, scikit-learn, XGBoost, ONNX Runtime, llama.cpp, int8 quantization
- **Tools:** Python, pytest, Qt 6, CMake, Git, GitHub Actions, Flask, MATLAB

### Languages
English · French · Spanish · Arabic · Kabyle

### Contact
[LinkedIn](https://www.linkedin.com/in/mohamed-amine-belkacem-262582391/) · [Portfolio](https://amineb.pages.dev)
