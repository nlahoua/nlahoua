# Nizar Lahouague

**Senior Software Engineer · Software Project Lead · Dipl.-Inf. (Embedded Systems)**

15+ years of experience in modular system architecture, hard-real-time control, and heterogeneous MPSoC/FPGA platforms (AMD Zynq UltraScale+, Embedded Linux / PetaLinux, ARM Cortex-R5 FreeRTOS & Bare-Metal, MicroBlaze Soft-Core NoC, VxWorks, C/C++, Lean 4 Formal Verification).

This account presents a curated engineering portfolio of independent reference architectures across real-time embedded systems, formal verification, enterprise platform modernization, quantitative financial systems, and operations-research software project management.

---

### Reference Architectures

| Repository | Domain | Highlights |
| :--- | :--- | :--- |
| **[helios-rt-kv260](https://github.com/nlahoua/helios-rt-kv260)** | Formal Real-Time Architecture & Tokamak Control | Formally verified (Lean 4 `v4.16.0`, `101` theorems, `0 sorry`) heterogeneous event-driven layered control benchmark on AMD Kria KV260 → K26C (`4× A53` lock-free split queues `3.88×` faster vs. mutex/`shared_ptr`, Dual `R5F` C17/C++20 Bare-Metal & FreeRTOS `V10.6.1` in zero-wait TCM @ `100 kHz` / `2.73 µs`, `200 MHz` PL `2× 32 KiB` TDP-BRAM, `N = 30` silicon audit, `TSan`/`MC-DC`/`100%` mutation & 1080p Mali-400 + Three.js 3D Tokamak Digital Twin) |
| **[excimer-laser-hil-kv260](https://github.com/nlahoua/excimer-laser-hil-kv260)** | FPGA Soft-Core NoC & Laser Physics HIL | Silicon-verified 16-core `4×4` MicroBlaze AXI4-Stream NoC (`125 MHz`, zero-DDR4 LMB-BRAM) for `157–308 nm` Excimer laser HIL & shot-to-shot control on AMD Kria KV260 → K26C (`0.32 µs` tail jitter = `13,999×` below `4× A53`, `3.01×` lower energy/shot across `N = 30` runs, Dual-3D WebGL + Mali-400 HDMI Digital Twin) |
| **[mpsoc-arch-bench-kv260](https://github.com/nlahoua/mpsoc-arch-bench-kv260)** | MPSoC Architecture & Real-Time Determinism | Silicon-verified 6-core Zynq UltraScale+ benchmark suite (`4× A53` + Dual `R5F` Bare-Metal/FreeRTOS V10.6.1, `200 MHz` AXI/`ACP`/DMA/Vitis HLS, `N = 100` tail-latency statistics & 1080p GLES2 3D Digital Twin) |
| **[ev-powertrain-hil-kv260](https://github.com/nlahoua/ev-powertrain-hil-kv260)** | Hard-Real-Time HIL & Control | 5-domain EV powertrain HIL on AMD Kria KV260 (`1 µs` FPGA IPMSM/SiC plant, `20 kHz` Cortex-R5F FOC, PL neural estimator, 1080p GLES2 Digital Twin) |
| **[edge-ai-dpu-kv260](https://github.com/nlahoua/edge-ai-dpu-kv260)** | Edge-AI & Safety Robotics | Deterministic C++20 platform with custom 26-layer INT8 Vitis HLS FPGA DPU (`142.857 MHz` AXI4 DMA) & DRM/KMS dashboard |
| **[realtime-od-kv260](https://github.com/nlahoua/realtime-od-kv260)** | FPGA Vision & Tracking | Real-time dual-core INT8 FPGA object detection, ByteTrack multi-object tracking & Mali-400 OpenGL ES command center |
| **[ocean-drive-kv260](https://github.com/nlahoua/ocean-drive-kv260)** | Heterogeneous Graphics & DMA | C99 3D engine (DRM/KMS/GBM + OpenGL ES 2.0) paired with a 4-channel Vitis HLS AXI4 DMA video filter co-processor |
| **[strangler-risk-platform](https://github.com/nlahoua/strangler-risk-platform)** | Enterprise Cloud Architecture | Strangler-Fig modernization platform (Java 21 LTS, Spring Boot 3.5, 26-container isolated TLS topology, Basel III Monte-Carlo & compliance) |
| **[quant-strategy-platform](https://github.com/nlahoua/quant-strategy-platform)** | Quantitative Finance & Zero-Trust Systems | 34-container bitemporal research & portfolio platform (`as_of` look-ahead barrier, SHA-256 DSR trial ledger, causal DSP/GARCH/stat-arb/HRP engines, German InvStG FIFO tax model & 3D spatial workbench) |
| **[gitquest](https://github.com/nlahoua/gitquest)** | Engineering PM & Operations Research | *Commit & Co.* deterministic agile simulation & OR suite (CPM/PERT, WSJF 0/1 Knapsack, EVM, Monte-Carlo) in Flutter · **[Live Web App](https://nlahoua.github.io/gitquest/)** |

---

### Core Focus & Stack

- **Embedded & MPSoC:** AMD Zynq UltraScale+ (Kria KV260 / K26C) & Zynq-7000, Vivado / Vitis HLS, MicroBlaze Soft-Core NoC, AXI4-Stream / TDP-BRAM / ACP Coherency & DMA, Embedded Linux (Ubuntu / PetaLinux), ARM Cortex-R5 (FreeRTOS, Bare-Metal, Zero-Wait TCM, OpenAMP RPMsg), VxWorks RTOS
- **Systems & Real-Time:** C99/C17, C++20/23, Lock-Free Concurrency, AArch64 NEON, Control Engineering, Computational Physics & Signal Processing, Real-Time Ethernet, Hardware-in-the-Loop (HIL), DRM/KMS, OpenGL ES 2.0 & WebGL Digital Twins
- **Architecture, Verification & Backend:** Modular System Specification, Formal Verification (Lean 4), UML-RT, Safety Verification (Unity, libFuzzer/ASan/TSan, MC/DC, Mutation Testing, IEC 61508 Traceability & FMEA), Java 21 / Spring Boot, Python 3.12 / DuckDB / PyArrow, Docker, Distributed Microservices, Telemetry (Prometheus / Grafana / InfluxDB)
- **Software Leadership:** Technical Project Lead, System Integration, Requirements Engineering, Quantitative Project Management
