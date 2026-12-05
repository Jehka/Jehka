<!-- ═══════════════════════════ HEADER ═══════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0b3d91,100:00b4d8&height=190&section=header&text=Jehkaran%20Singh&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=RTL%20%E2%86%92%20FPGA%20%E2%86%92%20Silicon&descSize=18&descAlignY=58" width="100%" alt="header"/>
</p>

<p align="center">
  <a href="https://github.com/Jehka">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=2800&pause=900&color=00B4D8&center=true&vCenter=true&width=640&lines=Building+a+RISC-V+SoC+from+pipeline+to+interconnect;Compute+%C2%B7+Memory+Systems+%C2%B7+Interconnect;5-stage+RV32I+%E2%80%94+hardware-verified+on+FPGA;Now+learning%3A+RTL-to-GDS+physical+implementation" alt="typing"/>
  </a>
</p>

<p align="center">
  <a href="https://theologysubtext.space"><img src="https://img.shields.io/badge/Portfolio-theologysubtext.space-0b3d91?style=for-the-badge&logo=googlechrome&logoColor=white" alt="portfolio"/></a>
  <img src="https://img.shields.io/badge/ECE-Microelectronics-00b4d8?style=for-the-badge" alt="ece"/>
  <img src="https://img.shields.io/badge/Open%20to-RTL%20%7C%20SoC%20%7C%20PD%20%7C%20Research-2ea043?style=for-the-badge" alt="open to"/>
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

> A system-level **RV32I SoC**, built and verified incrementally on FPGA — from processor microarchitecture through memory, DMA, interconnect and fault injection, heading toward an ASIC flow.

```mermaid
flowchart LR
    subgraph CPU["⚙️ RV32I 5-stage pipeline"]
        direction LR
        IF --> ID --> EX --> MEM --> WB
    end
    HZ["Hazard unit<br/>forwarding · load-use stall · branch flush"] -.-> CPU
    FI["💥 Fault injector"] -. corrupts pipeline state .-> CPU

    CPU --> IC["I-cache / D-cache<br/>direct-mapped"]
    IC --> XBAR
    DMA["Scatter-gather DMA"] --> XBAR

    XBAR{{"AXI4 interconnect<br/>multi-master · multi-slave<br/>arbitration"}}

    XBAR --> MEMORY[("Main memory")]
    XBAR --> UART["UART"]
    XBAR --> ACC["AXI-Lite accelerator"]
    UART -. CDC FIFO .-> HOST["🖥️ Host"]
```

| Block | What it does | Status |
|---|---|:---:|
| 5-stage RV32I pipeline | IF / ID / EX / MEM / WB, forwarding, hazard detection, load-use stalls, branch flushing | ✅ Runs bubble sort on FPGA, results checked over UART |
| CDC arbiter + timestamp engine | Heterogeneous clock-domain arbitration | ✅ ZedBoard bring-up · 321 LUTs · 365 FFs · 4× RAMB36 |
| Cache controller | Direct-mapped, AXI4 memory interface | 🔧 |
| Scatter-gather DMA | Descriptor-driven transfers | 🔧 |
| AXI4 interconnect | Multi-master / multi-slave crossbar with arbitration | 🔧 |
| Fault injection | Targets CPU pipeline state | 🔧 |
| RTL-to-GDS | OpenLane run of the SoC | 🗓️ |

<sub>✅ done &nbsp;·&nbsp; 🔧 in progress &nbsp;·&nbsp; 🗓️ planned</sub>

---

## 🔬 Other hardware

<details>
<summary><b>🕸️ Mini-NoC — 8-endpoint packet-switched interconnect</b> &nbsp;<code>SystemVerilog</code> <code>Vivado</code> <code>ZedBoard</code></summary>
<br/>

An 8-endpoint, bidirectional packet interconnect with a shared-memory endpoint — designed from my own written spec, with RTL, testbenches and an FPGA flow on the ZedBoard.

</details>

<details>
<summary><b>🧮 AI-assisted memory system — learned prefetching in hardware</b> &nbsp;<code>Verilog</code> <code>FPGA</code></summary>
<br/>

A 64×16 memory with a **stride predictor** and an **online-trained perceptron gate** that decides, in hardware, whether a prefetch is worth issuing.

</details>

<details>
<summary><b>🧱 RV64 processor</b> &nbsp;<code>Verilog</code> <code>Vivado</code> &nbsp;→ <a href="https://github.com/Jehka/rv64">repo</a></summary>
<br/>

A 64-bit processor in Verilog: ALU, register file, PC, instruction/data memory, control unit and testbench, plus delay / power / speed analysis.

</details>

<details>
<summary><b>⚡ AXI-Lite hardware accelerator</b> &nbsp;<code>SystemVerilog</code> <code>AXI-Lite</code> <code>Bare-metal C</code></summary>
<br/>

An AXI-Lite slave peripheral with register file, datapath and control FSM. Synthesized in Vivado, verified with directed SystemVerilog testbenches, and driven from **bare-metal firmware over MMIO** on FPGA.

```
 CPU ──MMIO──▶ [ AXI-Lite slave │ regfile │ FSM │ datapath ] ──▶ result reg
```

</details>

<details>
<summary><b>📡 Multichannel signal-processing system</b> &nbsp;<code>SPI</code> <code>FIR</code> <code>DSP</code></summary>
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
<summary><b>🔦 FPGA optical sensor acquisition</b> &nbsp;<code>Verilog</code> <code>CDC</code> <code>ModelSim</code></summary>
<br/>

Where this all started: **SPI ADC → FIFO → UART** with deterministic 1 kHz streaming, FIFO decoupling between acquisition and comms, and ModelSim verification.

</details>

<details>
<summary><b>📐 CMOS bandgap reference</b> &nbsp;<code>Analog</code> <code>SPICE</code></summary>
<br/>

An analog side-quest: a CMOS bandgap reference worked through from SPICE toward layout, as groundwork for mixed-signal design.

</details>

---

## 🔻 Moving toward silicon

```mermaid
flowchart LR
    RTL[RTL] --> SYN[Synthesis] --> CON[Constraints / STA] --> FP[Floorplan] --> PNR[Place & Route] --> CTS[Clock tree] --> TC[Timing closure] --> PV[DRC / LVS] --> GDS[(GDS)]
    style GDS fill:#0b3d91,color:#fff
```

**Capstone (team project):** a **low-power clock and data recovery (CDR) IC** for a high-speed serial link, taken through an RTL-to-GDS flow to a DRC/LVS-clean layout, with a small tapeout as a stretch goal.

**Certifications:** VLSI Design Flow: RTL to GDS (2026) · ISWDP Level 1 — Samsung / IISc / Synopsys (88%)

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
 │ BUILDING   │ MINERVA RISC-V SoC · Mini-NoC                       │
 │ LEARNING   │ ASIC physical implementation, RTL-to-GDS            │
 │ EXPLORING  │ High-speed serial links · clock & data recovery     │
 │ LOOKING    │ RTL / FPGA / SoC / Physical Design roles,           │
 │   FOR      │ and research positions in computer architecture     │
 └────────────┴─────────────────────────────────────────────────────┘
```

<p align="center">
  Working on similar hardware? Explore the repos or reach out via <a href="https://theologysubtext.space">my portfolio</a>.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00b4d8,50:0b3d91,100:0d1117&height=110&section=footer" width="100%" alt="footer"/>
</p>
