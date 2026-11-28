# 32-bit ARM Single-Cycle Processor

A 32-bit ARM-style single-cycle processor implemented in **SystemVerilog (`.sv`)**.

This project was developed as the final term project for **Digital Design and Microprocessor (ELT3290)** at the **University of Technology and Engineering, Vietnam National University**.

![Language](https://img.shields.io/badge/Language-SystemVerilog-blue)
![EDA Tool](https://img.shields.io/badge/EDA-Intel%20Quartus%20Prime-0071C5)
![Target FPGA](https://img.shields.io/badge/FPGA-Intel%20MAX%2010%20(10M50DAF484C7G)-green)
![Simulation](https://img.shields.io/badge/Simulation-ModelSim%20%2F%20QuestaSim-orange)

---

## 1. Architecture

The processor uses a **Harvard architecture**, with separate instruction memory (`IMEM`) and data memory (`DMEM`).

It completes the five conceptual stages—**Fetch → Decode → Execute → Memory → Write-Back**—within a single clock cycle (**CPI = 1**). The design is based on the 32-bit ARM model described in *Digital Design and Computer Architecture: ARM Edition* by Sarah L. Harris and David Money Harris.

### Key Features

- **Data and address width:** 32-bit; word-aligned and byte-addressable.
- **Register file:** 16 × 32-bit registers (`R0`–`R15`). `R15` serves as the Program Counter (`PC`) and implements the ARM `PC + 8` read behavior.
- **ALU:** 32-bit ALU supporting four basic operations: `ADD`, `SUB`, `AND`, and `ORR`.
- **Status flags:** Generates the four `NZCV` flags: Negative, Zero, Carry, and Overflow.
- **Conditional execution:** The `conditional_logic` block stores the status flags and evaluates the 4-bit condition code `Cond[31:28]` for each instruction.
- **Memory access:** `IMEM` is a ROM initialized from `memfile.dat`. `DMEM` is a RAM with synchronous writes and combinational reads, allowing `LDR` and `STR` operations to complete in one cycle.

### Supported Instruction Set

| Instruction Group | `Op[27:26]` | Example Instructions | Description |
| --- | :---: | --- | --- |
| Data Processing | `00` | `ADD`, `SUB`, `AND`, `ORR`, `ADDS`, `SUBS` | Arithmetic and logical operations using registers or an 8-bit immediate; optionally updates `NZCV` flags |
| Memory Access | `01` | `LDR`, `STR` | Loads or stores one 32-bit word using a 12-bit immediate offset |
| Branch | `10` | `B`, `BEQ`, `BNE`, `BGE`, … | Unconditional and conditional branches |

### Block Diagram

![Processor Block Diagram](docs/images/block_diagram.png)

### RTL Viewer

![Processor Block Diagram](docs/images/RTL_viewer.png)


---

## 2. Project Structure

```text
single-cycle-processor/
├── cpu_core/
│   ├── conditional_logic/
│   │   ├── conditional_check.sv
│   │   └── conditional_logic.sv
│   ├── decoder/
│   │   ├── alu_decoder.sv
│   │   ├── decoder.sv
│   │   ├── main_decoder.sv
│   │   └── pc_logic.sv
│   └── control_unit.sv
├── datapath/
│   ├── adder.sv
│   ├── alu.sv
│   ├── datapath.sv
│   ├── extend.sv
│   ├── mux_2.sv
│   ├── pc.sv
│   └── reg_file.sv
├── memory/
│   ├── dmem.sv
│   ├── imem.sv
│   └── memfile.dat
├── test_bench/
│   └── tb_single_cycle_processor.sv
├── simulation/
│   └── modelsim/
│       ├── gate_work/
│       ├── rtl_work/
│       ├── memfile.dat
│       ├── modelsim.ini
│       ├── msim_transcript
│       └── ModelSim simulation scripts (.do)
├── single_cycle_processor_32bit_top.sv
├── single_cycle_processor_32bit.qpf
└── single_cycle_processor_32bit_top.qsf
```

---

## 3. Synthesis Results

### Project Information

| Item | Value |
| --- | --- |
| Project / Revision | `single_cycle_processor_32bit_top` |
| Top-Level Entity | `single_cycle_processor_32bit_top` |
| Quartus Prime Version | 20.1.0 Build 711 (06/05/2020), Lite Edition |
| FPGA Family | MAX 10 |
| Device | `10M50DAF484C7G` |
| Timing Models | Final |
| Report Date | November 21, 2026 |

### Resource Utilization

| Resource | Used | Available | Utilization |
| --- | ---: | ---: | ---: |
| Logic elements | 11,732 | 49,760 | 24% |
| Combinational functions | 6,881 | 49,760 | 14% |
| Dedicated logic registers | 8,705 | 49,760 | 17% |
| Pins | 209 | 360 | 58% |
| Virtual pins | 0 | — | — |
| Memory bits | 0 | 1,677,312 | 0% |
| Embedded 9-bit multiplier elements | 0 | 288 | 0% |
| PLLs | 0 | 4 | 0% |
| UFM blocks | 0 | 1 | 0% |
| ADC blocks | 0 | 2 | 0% |

**Total registers (reported separately):** 8,705

---

## 4. References

- Sarah L. Harris and David Money Harris, *Digital Design and Computer Architecture: ARM Edition*. Morgan Kaufmann.

- Chapter 6: Digital Design and Computer Architecture: ARM Edition. Slide bài học DDCAarm_Chương 6

- Chapter 7: Digital Design and Computer Architecture: ARM Edition. Slide bài học: DDCAarm_Chương 7

- Intel Corporation. Intel Quartus Prime Standard Edition User Guide: Getting Started.

- IEEE.(2023).IEEE Standard for SystemVerilog – Unified Hardware Design, Specification, and Verification Language. IEEE Std 1800-2023. Institute of Electrical and Electronics Engineers. https://standards.ieee.org/ieee/1800/7743/

## 5. Author and Supervisor

- **Author:** Giáp Minh Hiếu (24020498)
- **Supervisor:** Assoc. Prof. Dr. Phạm Đức Quang
## 6. Tool used
- Quatus lite 20.1
- ModelSim Altera
