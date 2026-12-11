# Adaptive Precision Radix-16 Posit Multiplier for FPGA-Based DNN Acceleration

Verilog implementation of a posit multiplier for deep neural network (DNN) hardware, with a small DNN accelerator built around it and implemented on an FPGA in Vivado.

**Paper:** [An Adaptive Precision Radix-16 Posit Multiplier for High-Performance FPGA-Based Deep Neural Network Acceleration](https://ieeexplore.ieee.org/document/11762378), 11th International Conference on Communication and Electronics Systems (ICCES 2026), PPG Institute of Technology, Coimbatore, 14–16 October 2026.

> The RTL sources and testbenches will be uploaded to [`rtl/`](rtl) and [`sim/`](sim) soon. This page records the design and the measured results.

## Why posit?

Posit is an alternative to IEEE floating point. Its variable-length *regime* field gives more precision around 1.0, where most DNN weights and activations sit, and wider dynamic range for the same bit width. That lets a DNN use narrower numbers, which means smaller and lower-power multipliers.

A posit number has four fields:

| Field | Meaning |
|---|---|
| Sign | 1 bit |
| Regime | run of identical bits that sets a coarse scale |
| Exponent | fine scale (es bits) |
| Fraction | mantissa bits left over after the regime and exponent |

## Design

### Posit multiplier

The multiplier decodes both operands (sign, regime, exponent, fraction), multiplies the fractions, adds the scales, then normalizes and re-encodes the result as a posit.

![8-bit posit multiplier RTL schematic](docs/figures/posit8_rtl_schematic.png)

*8-bit posit multiplier, elaborated RTL schematic in Vivado: two's-complement handling for negative inputs, fraction multiply, sign XOR and output selection.*

### DNN accelerator

The multiplier is used as the multiply unit of a small matrix-multiply DNN accelerator with 16-bit inputs and 32-bit accumulated outputs.

![DNN accelerator simulation](docs/figures/dnn_accel_simulation.png)

*Behavioral simulation of the DNN accelerator (`dnn_accel.v`): inputs a0–a3 and b0–b3, outputs c00–c03.*

## Results (conference version, 8-bit)

### Resource utilization

| Resource | Available | Used | Utilization |
|---|---:|---:|---:|
| LUTs | 11,520 | 185 | 1.61% |
| Flip-flops | 23,040 | 128 | 0.56% |
| BRAM | 36 | 0 | 0.00% |
| DSP slices | 80 | 0 | 0.00% |
| CARRY8 | 1,440 | 24 | 1.67% |
| Global clock buffers | 24 | 1 | 4.17% |

The design uses no DSP slices or block RAM.

### Timing

| Parameter | Value |
|---|---:|
| Critical path delay | 4.85 ns |
| Maximum frequency (Fmax) | 206.2 MHz |
| Worst negative slack (WNS) | +1.23 ns |
| Total negative slack (TNS) | 0 ns |

### Power

| Parameter | Value |
|---|---:|
| Dynamic power | 24.8 mW |
| Static power | 82.3 mW |
| Total power | 107.1 mW |

### Performance metrics

| Metric | Value |
|---|---:|
| Area | 185 LUTs |
| Delay | 4.85 ns |
| Power-delay product (PDP) | 0.519 pJ |
| Energy-delay product (EDP) | 2.52 pJ·ns |
| Area-delay product (ADP) | 897.25 LUT·ns |
| Throughput | 206.2 Mbps (8-bit) |
| Throughput per area | 1.11 Mbps/LUT |
| Power efficiency | 1.93 Mbps/mW |

### Comparison with conventional multipliers

| Design | LUTs | FFs | Delay (ns) | Fmax (MHz) | Power (mW) | PDP (pJ) | EDP (pJ·ns) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Booth multiplier | 245 | 170 | 5.92 | 168.9 | 132.4 | 0.784 | 4.64 |
| Wallace tree multiplier | 221 | 154 | 5.38 | 185.8 | 118.6 | 0.638 | 3.43 |
| Dadda multiplier | 205 | 146 | 5.12 | 195.3 | 113.2 | 0.580 | 2.97 |
| **Proposed posit multiplier** | **185** | **128** | **4.85** | **206.2** | **107.1** | **0.519** | **2.52** |

Compared with the Dadda multiplier, the proposed design uses 20 fewer LUTs and has about 11% lower PDP.

### How the metrics are defined

| Metric | Formula | Unit |
|---|---|---|
| Area | LUTs + FFs + BRAMs used | LUTs |
| Delay (Tpd) | critical path delay | ns |
| Fmax | 1 / Tpd | MHz |
| Total power | dynamic + static | mW |
| PDP | power × Tpd | pJ |
| EDP | power × Tpd² | pJ·ns |
| ADP | area × delay | LUT·ns |
| Throughput | bits processed per second | Mbps |
| Throughput per area | throughput / area | Mbps/LUT |
| Power efficiency | throughput / power | Mbps/mW |

## Journal extension (in progress)

The design is being extended to a 16-bit posit multiplier and a larger DNN accelerator.

![16-bit posit multiplier waveform](docs/figures/posit16_multiplier_waveform.png)

*16-bit posit multiplier simulation: decoded fields of both operands (regime k, exponent e, fraction f), the intermediate product and the normalized result P.*

![DNN accelerator schematic](docs/figures/dnn_accel_schematic.png)

*DNN accelerator, elaborated schematic.*

![DNN accelerator processing-element array](docs/figures/dnn_accel_pe_array_schematic.png)

*Processing-element array of the accelerator.*

## Repository layout

```
docs/figures/   schematics and simulation waveforms
rtl/            Verilog sources (to be uploaded)
sim/            testbenches (to be uploaded)
```

## Tools

Xilinx Vivado (synthesis, implementation, timing and power analysis, behavioral simulation), Verilog HDL.

## Authors

Praaveen Hari G S, with Dr. C. Ganesh Babu and co-authors. See the [IEEE Xplore page](https://ieeexplore.ieee.org/document/11762378) for the full author list.
