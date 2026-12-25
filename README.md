<!-- ═══════════════════════════ HEADER ═══════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0b3d91,100:00b4d8&height=190&section=header&text=Jehkaran%20Singh&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=RTL%20%E2%86%92%20FPGA%20%E2%86%92%20Silicon&descSize=18&descAlignY=58" width="100%" alt="header"/>
</p>

<p align="center">
  <a href="https://github.com/Jehka">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=2800&pause=900&color=00B4D8&center=true&vCenter=true&width=640&lines=A+RISC-V+SoC%2C+from+RTL+to+GDS;Compute+%C2%B7+Memory+Systems+%C2%B7+Interconnect;5-stage+RV32I+%E2%80%94+hardware-verified+on+FPGA;1%2C312+faults+injected+on+real+hardware" alt="typing"/>
  </a>
</p>

<p align="center">
  <a href="https://jehka.github.io"><img src="https://img.shields.io/badge/Portfolio-jehka.github.io-0b3d91?style=for-the-badge&logo=googlechrome&logoColor=white" alt="portfolio"/></a>
  <a href="https://theologysubtext.space"><img src="https://img.shields.io/badge/Writing-theologysubtext.space-283272?style=for-the-badge" alt="writing"/></a>
  <a href="https://www.linkedin.com/in/jehkaran"><img src="https://img.shields.io/badge/LinkedIn-jehkaran-0a66c2?style=for-the-badge" alt="linkedin"/></a>
  <img src="https://img.shields.io/badge/ECE-Microelectronics-00b4d8?style=for-the-badge" alt="ece"/>
  <img src="https://img.shields.io/badge/Open%20to-Research%20%7C%20RTL%20%7C%20SoC%20%7C%20PD-2ea043?style=for-the-badge" alt="open to"/>
</p>

---

```systemverilog
module jehkaran_singh #(
  parameter string DEGREE  = "B.Tech, Electronics & Computer Engineering (Microelectronics)",
  parameter string FOCUS   = "RTL Design · Computer Architecture · FPGA · SoC · ASIC/VLSI"
)(
  input  logic        clk,          // curiosity, free-running
  input  logic        rst_n,        // never asserted
  input  spec_t       idea,
  output silicon_t    working_hardware
);
  // I care about how whole digital systems fit together —
  // not RTL blocks in isolation.
  always_ff @(posedge clk)
    working_hardware <= tapeout(physical_design(fpga_validate(rtl(idea))));
endmodule
```

---

## 🧠 MINERVA — RISC-V SoC

> An **RV32I SoC** built in phases, verified on a ZedBoard, then taken to a finished layout on Sky130. Everything is in the **[MINERVA repo](https://github.com/Jehka/minervaPortfolio)**, and you can [flip bits in it yourself](https://jehka.github.io/#flip).

```mermaid
flowchart LR
    subgraph CPU["⚙️ RV32I 5-stage pipeline"]
        direction LR
        IF --> ID --> EX --> MEM --> WB
    end
    HZ["Hazard unit<br/>forwarding · load-use stall · branch flush"] -.-> CPU

    MEM --> CACHE["L1 cache<br/>direct-mapped · write-back"]
    CACHE --> ARB["Arbiter"]
    DMA["DMA engine"] --> ARB --> XBAR
    IF -- instruction fetch --> XBAR
    FI["💥 Fault-injection master"] --> XBAR

    XBAR{{"AXI4-Lite crossbar<br/>3 masters × 4 slaves<br/>round-robin"}}

    XBAR --> DMEM[("Data memory")]
    XBAR --> IMEM[("Instruction memory")]
    XBAR --> DREG["DMA registers"]
```

| Block | What it does | Status |
|---|---|:---:|
| 5-stage RV32I pipeline | Forwarding, load-use stalls, branch flushing | ✅ Bubble sort on FPGA, checked over UART |
| CDC arbiter + timestamp engine | Heterogeneous clock-domain arbitration | ✅ ZedBoard · 321 LUTs · 365 FFs · 4× RAMB36 |
| L1 cache + DMA engine | Direct-mapped write-back cache, AXI4-Lite DMA master | ✅ Verified on hardware |
| AXI4-Lite crossbar | Multi-master, multi-slave, round-robin arbitration | ✅ Closed at 100 MHz |
| Fault injection | 1,312 single-bit faults: 49% silent corruption, 30% hang, 21% masked | ✅ Reference model agrees on all 1,256 classified runs |
| RTL-to-GDS | Sky130 with 3 kB of SRAM macros, 1.96 mm² | ✅ 45 MHz across nine PVT corners, DRC / LVS clean |

<sub>The layout is finished but has not been fabricated.</sub>

---

## 🔬 Other hardware

<details>
<summary><b>🕸️ Mini-NoC — 8-endpoint packet-switched interconnect</b> &nbsp;<code>SystemVerilog</code> <code>Vivado</code> <code>ZedBoard</code> &nbsp;→ <a href="https://github.com/Jehka/miniNOC">repo</a></summary>
<br/>

An 8-endpoint, bidirectional packet interconnect with a shared-memory endpoint, designed from my own written spec. It closes timing at **70 MHz** on the ZedBoard, every endpoint answers to its own **IP address**, and the testbenches caught **11 of 11** planted bugs.

</details>

<details>
<summary><b>🗣️ LPULite port — language-model accelerator on a ZedBoard</b> &nbsp;<code>SystemVerilog</code> <code>Vivado</code> &nbsp;→ <a href="https://github.com/Jehka/LPULite">repo</a></summary>
<br/>

A port of the open-source LPULite accelerator from an Intel Cyclone V to a Zynq-7020. Merging shifters that are never active together saved about **3,000 LUTs**, and a hardware loader raised throughput **2.3×**.

</details>

<details>
<summary><b>🧮 AI-assisted memory system — learned prefetching in hardware</b> &nbsp;<code>Verilog</code> <code>FPGA</code> &nbsp;→ <a href="https://github.com/Jehka/aiMemory">repo</a></summary>
<br/>

A 64×16 memory with a **stride predictor** and an **online-trained perceptron gate** that decides, in hardware, whether a prefetch is worth issuing. Mean read latency falls **28%** in simulation.

</details>

<details>
<summary><b>🧱 RV64 processor</b> &nbsp;<code>Verilog</code> <code>Vivado</code> &nbsp;→ <a href="https://github.com/Jehka/rv64">repo</a></summary>
<br/>

A 64-bit processor in Verilog: ALU, register file, PC, instruction/data memory, control unit and testbench, plus delay / power / speed analysis.

</details>

<details>
<summary><b>⚡ AXI-Lite hardware accelerator</b> &nbsp;<code>SystemVerilog</code> <code>AXI-Lite</code> <code>Bare-metal C</code> &nbsp;→ <a href="https://github.com/Jehka/fpgaAxiAccelerator">repo</a></summary>
<br/>

An AXI-Lite slave peripheral with register file, datapath and control FSM. Synthesized in Vivado, verified with directed SystemVerilog testbenches, and driven from **bare-metal firmware over MMIO** on FPGA.

```
 CPU ──MMIO──▶ [ AXI-Lite slave │ regfile │ FSM │ datapath ] ──▶ result reg
```

</details>

<details>
<summary><b>📡 Multichannel signal-processing system</b> &nbsp;<code>SPI</code> <code>FIR</code> <code>DSP</code> &nbsp;→ <a href="https://github.com/Jehka/multiSignalProcessing">repo</a></summary>
<br/>

A 3-channel FPGA architecture: round-robin SPI acquisition → per-channel FIR filtering → tagged FIFO → framed UART, with a central DSP core. The goal is deterministic on-fabric processing with no host processor in the loop.

```mermaid
flowchart LR
    A1[ADC ch0] & A2[ADC ch1] & A3[ADC ch2] --> SPI[Round-robin SPI]
    SPI --> F1[FIR] & F2[FIR] & F3[FIR]
    F1 & F2 & F3 --> T[Tagged FIFO] --> DSP[DSP core] --> U[Framed UART]
```

</details>

<details>
<summary><b>🔦 FPGA optical sensor acquisition</b> &nbsp;<code>Verilog</code> <code>CDC</code> <code>ModelSim</code> &nbsp;→ <a href="https://github.com/Jehka/opticalFPGADataAcquistion">repo</a></summary>
<br/>

Where this all started: **SPI ADC → FIFO → UART** with deterministic 1 kHz streaming, FIFO decoupling between acquisition and comms, and ModelSim verification.

</details>

<details>
<summary><b>📶 Package signal integrity</b> &nbsp;<code>Ansys Q2D</code> <code>Python</code> &nbsp;→ <a href="https://github.com/Jehka/package-interconnect-signal-integrity">repo</a></summary>
<br/>

Field extraction and crosstalk for microstrip, stripline and embedded package traces, with the headline numbers recomputed in Python.

</details>

<details>
<summary><b>📐 CMOS bandgap reference</b> &nbsp;<code>Analog</code> <code>SPICE</code></summary>
<br/>

An analog side-quest: a CMOS bandgap reference worked through from SPICE toward layout, as groundwork for mixed-signal design.

</details>

---

## 🔻 From RTL to layout

```mermaid
flowchart LR
    RTL[RTL] --> SYN[Synthesis] --> CON[Constraints / STA] --> FP[Floorplan] --> PNR[Place & Route] --> CTS[Clock tree] --> TC[Timing closure] --> PV[DRC / LVS] --> GDS[(GDS)]
    style GDS fill:#0b3d91,color:#fff
```

**Capstone (team project):** a **low-power clock and data recovery (CDR) IC** for a high-speed serial link, taken through an RTL-to-GDS flow to a DRC/LVS-clean layout, with a small tapeout as a stretch goal.

**Certifications:** VLSI Design Flow: RTL to GDS (2026) · ISWDP Advanced Level — Samsung / IISc / Synopsys

---

## 🧰 Toolbox

<table>
<tr><td><b>HDL & design</b></td><td>
<img src="https://img.shields.io/badge/SystemVerilog-1f6feb?style=flat-square"/>
<img src="https://img.shields.io/badge/Verilog-1f6feb?style=flat-square"/>
<img src="https://img.shields.io/badge/VHDL-1f6feb?style=flat-square"/>
<img src="https://img.shields.io/badge/FSMs%20%C2%B7%20Pipelining%20%C2%B7%20CDC-1f6feb?style=flat-square"/>
<img src="https://img.shields.io/badge/AXI4%20%C2%B7%20AXI--Lite%20%C2%B7%20MMIO-1f6feb?style=flat-square"/>
</td></tr>
<tr><td><b>Architecture</b></td><td>
<img src="https://img.shields.io/badge/RISC--V-283272?style=flat-square&logo=riscv&logoColor=white"/>
<img src="https://img.shields.io/badge/Caches-283272?style=flat-square"/>
<img src="https://img.shields.io/badge/DMA-283272?style=flat-square"/>
<img src="https://img.shields.io/badge/Interconnects%20%2F%20NoC-283272?style=flat-square"/>
</td></tr>
<tr><td><b>FPGA / ASIC</b></td><td>
<img src="https://img.shields.io/badge/Vivado-c33a3a?style=flat-square&logo=amd&logoColor=white"/>
<img src="https://img.shields.io/badge/ModelSim-c33a3a?style=flat-square"/>
<img src="https://img.shields.io/badge/Verilator-c33a3a?style=flat-square"/>
<img src="https://img.shields.io/badge/Icarus-c33a3a?style=flat-square"/>
<img src="https://img.shields.io/badge/Yosys-c33a3a?style=flat-square"/>
<img src="https://img.shields.io/badge/Cadence-c33a3a?style=flat-square"/>
<img src="https://img.shields.io/badge/OpenLane-c33a3a?style=flat-square"/>
<img src="https://img.shields.io/badge/SKY130-c33a3a?style=flat-square"/>
</td></tr>
<tr><td><b>Embedded</b></td><td>
<img src="https://img.shields.io/badge/C-555555?style=flat-square&logo=c&logoColor=white"/>
<img src="https://img.shields.io/badge/C%2B%2B-555555?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/Bare--metal-555555?style=flat-square"/>
<img src="https://img.shields.io/badge/FreeRTOS-555555?style=flat-square"/>
</td></tr>
<tr><td><b>Dev</b></td><td>
<img src="https://img.shields.io/badge/Python-2ea043?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-2ea043?style=flat-square&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-2ea043?style=flat-square&logo=linux&logoColor=white"/>
<img src="https://img.shields.io/badge/MATLAB-2ea043?style=flat-square"/>
</td></tr>
</table>

---

## 📟 Status register

```
 ┌────────────┬─────────────────────────────────────────────────────┐
 │ RESEARCH   │ Intern, A2A Lab, IIIT Delhi (January to June 2027)  │
 │ BUILDING   │ Clock and data recovery IC (team capstone)          │
 │ EXPLORING  │ FPGA acceleration on PYNQ and RFSoC                 │
 │ LOOKING    │ Research in computer architecture and hardware      │
 │   FOR      │ acceleration; RTL / FPGA / SoC / PD roles           │
 └────────────┴─────────────────────────────────────────────────────┘
```

<p align="center">
  Working on similar hardware? Explore the repos or reach out via <a href="https://jehka.github.io">my portfolio</a>.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00b4d8,50:0b3d91,100:0d1117&height=110&section=footer" width="100%" alt="footer"/>
</p>
