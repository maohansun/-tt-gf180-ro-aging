
# GF180MCU Ring-Oscillator Test Chip

**Author:** Maohan Sun | Central South University

**Technology:** GF180MCU 180 nm CMOS

**Shuttle:** Tiny Tapeout GF 26c | Project ID: 6423

[Official Project](https://app.tinytapeout.com/projects/6423) |
[Integrated Design](https://github.com/TinyTapeout/tinytapeout-gf-26c/tree/main/projects/tt_um_maohansun_ro_aging) |
[RTL Verification](https://github.com/maohansun/-tt-gf180-ro-aging/actions/runs/42186338241) |
[ASIC Build](https://github.com/maohansun/-tt-gf180-ro-aging/actions/runs/42186337772)

## Overview

This project implements a 52-ring-oscillator test chip for investigating process variation, workload-dependent timing, and CMOS aging-related effects.

The architecture incorporates inverter, NAND2, and NOR2 ring oscillators with different transistor-stack input positions, replicated AC/DC stress groups, and an on-chip frequency measurement system.

## Design Specifications

| Parameter | Specification |
|---|---|
| Process | GF180MCU 180 nm |
| Ring oscillators | 52 |
| Gate configurations | INV, NAND2-A1/A2, NOR2-A1/A2 |
| Ring lengths | 15, 31, and 63 stages |
| Stress conditions | AC and DC |
| Frequency counter | 24-bit ripple counter |
| Reference clock | 10 MHz |
| Measurement windows | 1024, 4096, 16384, 65536 cycles |
| HDL | Verilog |
| ASIC implementation | LibreLane |
| Verification | Icarus Verilog and cocotb |
| Tile allocation | 1 x 2 |

## Architecture

```mermaid
flowchart TD
    A[52 Ring Oscillators] --> B[Ring Selection]
    B --> C[24-bit Frequency Counter]
    D[10 MHz Reference Clock] --> E[Measurement Controller]
    E --> A
    E --> C
    C --> F[8-bit Digital Readout]
    G[AC/DC Stress Control] --> A
```

### Ring-Oscillator Configurations

| Ring index | Configuration | Stages |
|---|---|---:|
| 0-9 | INV | 31 |
| 10-19 | NAND2-A1 | 31 |
| 20-29 | NAND2-A2 | 31 |
| 30-39 | NOR2-A1 | 31 |
| 40-49 | NOR2-A2 | 31 |
| 50 | INV, AC group | 15 |
| 51 | INV, DC group | 63 |

Each of the five main configurations contains five AC/DC pairs. Alternative input positions in NAND2 and NOR2 cells enable comparative investigations of transistor-stack-dependent timing behavior.

The oscillator frequency is calculated as:

$$
f_{\mathrm{RO}}=\frac{C f_{\mathrm{clk}}}{2^K}
$$

where C is the measured counter value and K is selected from 10, 12, 14, and 16.

## Repository Structure

| File | Description |
|---|---|
| `src/project.v` | Top-level architecture, measurement controller and frequency counter |
| `src/ro_ring.v` | Parameterized ring-oscillator structures |
| `src/ro_cells.v` | GF180MCU standard-cell instantiations |
| `src/config.json` | Physical implementation configuration |
| `test/test.py` | cocotb verification |
| `info.yaml` | Project specifications and pin assignments |
| `docs/info.md` | Operating instructions |

## Verification and ASIC Implementation

- RTL functional simulation completed.
- Frequency-counting tests cover 13 representative ring oscillators using behavioral delay models.
- Gate-level control-path verification completed.
- Automated ASIC layout generation and Tiny Tapeout prechecks completed.
- Design integrated into the official Tiny Tapeout GF 26c repository.

The submitted design is traceable to commit:

`11c4767cfa23781375c142d79728866245408c01`

Behavioral simulation does not establish physical oscillator frequencies. Automated implementation and precheck results do not constitute full timing sign-off or silicon validation.

## Running RTL Simulation

With Python, Icarus Verilog and Make installed:

```bash
git clone https://github.com/maohansun/-tt-gf180-ro-aging.git
cd ./-tt-gf180-ro-aging/test
python -m pip install -r requirements.txt
make -B
```

For pin assignments, measurement procedures and stress-control instructions, see the [technical documentation](docs/info.md).

## Related Research

- **Path-State-Dependent Aging-Direction Sensitivity in CMOS NOR2 Chains**, IEEE Access, 2026.  
  [Publication DOI](https://doi.org/10.1109/ACCESS.2026.3753436) | [Research Data](https://doi.org/10.21227/f9f2-9s58)

- **Characterization-History Dependence of Threshold-Voltage Sensitivity in NOR2 Gate Chains**.  
  [Open Research Data and Reproducibility Materials](https://doi.org/10.5281/zenodo.23911543)

The test chip is intended to support future experimental investigations of circuit timing and reliability. Silicon measurements remain pending.

## License

Apache License 2.0. See [LICENSE](LICENSE).
