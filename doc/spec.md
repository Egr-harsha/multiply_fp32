# fmultiplier — FP32 Multiplier (Handshake, Multi-Cycle, IEEE-754)

## Overview
`fmultiplier` is a **multi-cycle** single-precision floating-point multiplier that accepts one operation at a time using a **valid/out_valid** handshake. Internally it runs a staged pipeline controlled by a small FSM (`counter`) and produces a 32-bit IEEE-754 binary32 result.

This design currently targets:
- **Bit-accurate results for normal FP32 numbers** (typical IEEE-754 behavior with round-to-nearest-even),
- Deterministic latency (fixed number of cycles from `valid` to `out_valid`),
- The design behaves as: z = a*b 
- z, a and b are single precision 32-bit IEEE-754 numbers

---

## Interface

### Ports
| Port | Dir | Width | Description |
|------|-----|-------|-------------|
| `clk`   | in | 1 | Clock |
| `rst`   | in | 1 | Async reset (posedge) |
| `valid` | in | 1 | **1-cycle start pulse**; accepted only when not busy |
| `a`     |  in | 32 | Operand A (FP32 bits) |
| `b`     | in | 32 | Operand B (FP32 bits) |
| `z`         | out | 32 | Result (FP32 bits) |
| `out_valid` | out | 1 | **1-cycle pulse** when `z` is updated/valid |

### Handshake contract
- When `busy==0`, a high `valid` on a rising edge **starts** an operation:
  - `a` and `b` are **registered** into internal regs `a_r` and `b_r`.
  - The FSM begins at `counter = 1`.
- While `busy==1`, new `valid` pulses are **ignored**.
- When the operation completes:
  - `z` is updated,
  - `out_valid` pulses high for 1 clock cycle,
  - `busy` is cleared.

---

## Latency and Throughput

### Latency
- Fixed latency of **7 stages**.
- In this implementation the operation begins at stage `counter=1` and completes at `counter=7`.
- `out_valid` asserts on the cycle where stage 7 packing finishes.

A safe expectation for system-level timing is:
- **`out_valid` occurs 7 clock cycles after the start edge** (the clock edge where `valid` was sampled when idle).

### Throughput
- **Not pipelined** (single-issue).
- Max throughput is **1 result per 7 cycles** (assuming `valid` is asserted only when idle).
---

## Internal Data Model (IEEE-754 binary32)
For each operand:
- `sign` = bit 31
- `exp`  = bits 30:23 (biased exponent)
- `mant` = bits 22:0 (fraction)

Internal signals:
- `a_s, b_s, z_s`: sign bits
- `a_e, b_e, z_e`: signed exponent in *unbiased* domain (stored as 10-bit regs, used with `$signed`)
- `a_m, b_m, z_m`: mantissas extended to 24-bit with hidden 1 when applicable
- `product`: 50-bit product of mantissas
- `guard_bit`, `round_bit`, `sticky`: rounding support bits for RNE.

---

## FSM / Pipeline Stages

All FSM state variables and internal data registers must be declared as global module-level signals or within clearly separated, 
named procedural blocks to ensure error-free compilation with standard toolchains. 
All stage actions are performed inside a single sequential always block using case(counter).


### Stage 1 — Unpack
- Extract mantissas into 24-bit regs (initially `{1'b0, frac}`).
- Convert biased exponent into unbiased form: `exp - 127`.
- Capture signs.

### Stage 2 — Special classification + denormal setup
- Implement explicit state-machine branches to handle the complete identification of special input conditions (NaN, Infinity, Zero) using your derived classification wires.
- If a special condition is detected, a dedicated special_case flag and a special_z value register must be written to capture the expected constant outputs (e.g., 32'h7FC0_0000 for NaN). This flag will bypass operational arithmetic in subsequent stages.
- For normal operation:
  - If exponent is nonzero => sets implicit leading 1: a_m[23] = 1.
  - If exponent is zero (subnormal) => forces exponent to -126 (subnormal exponent baseline)

### Stage 3 — Input normalization (lightweight)
- Controlled by the special_case bypass. If special_case is active, skip calculation
- If mantissa MSB is not set, shift left and decrement exponent.
- This is mainly relevant for denormal handling; for strictly normal inputs, this typically does nothing.

### Stage 4 — Multiply core
- Controlled by the special_case bypass.
- Compute result sign: `z_s = a_s ^ b_s`
- Exponent add: `z_e = a_e + b_e + 1`
- Mantissa product: `product = a_m * b_m * 4`
  - The `*4` scaling aligns the product for extraction into `{z_m, G, R, S}`.

### Stage 5 — Extract mantissa + rounding bits
- Controlled by the special_case bypass.
- `z_m = product[49:26]`
- `guard_bit = product[25]`
- `round_bit = product[24]`
- `sticky = OR(product[23:0])`

### Stage 6 — Normalize + Round-to-Nearest-Even (RNE)
This stage performs:
- Controlled by the special_case bypass. This stage contains tight single-cycle sequential dependencies. To resolve calculations properly without stale register evaluation or off-by-one errors, intermediate calculations must use temporary blocking logic variables (=) to ensure data dependencies resolve fully before assigning back to non-blocking pipeline registers (<=).
1. **Underflow alignment** toward exponent -126:
   - Underflow testing and shift right alignment must be computed before checking or executing normal mantissa left-shifting.
   - When z_e < -126, compute shift amount sh = (-126 - z_e).
   - Perform the right shift. Do not omit or truncate paths for shifts greater than 3 bits. You must implement either a loop bound structure over 24 bits or
   a complete case selection matrix to correctly evaluate all dropped data, guard_bit, round_bit, and accumulated sticky bits concurrently.
   - Force the exponent register to -126.

2. **Normalize** if MSB missing:
   - left-shift mantissa while adjusting exponent, carrying guard into LSB
3. **RNE rounding**:
   - Evaluate your unified intermediate variables: If G == 1 and (R || S || LSB) then increment mantissa.
   - Handles carry-out from rounding: 
    - If rounding overflows mantissa (== 24'hFFFFFF or carry out), set mantissa to 0x800000 and increment exponent.

### Stage 7 — Pack
- Special Path: If special_case was flagged, drive z <= special_z directly
- For normal path:
  - Pack sign, biased exponent, fraction.
  - If exponent indicates overflow (z_e >= 128) -> output INF ({z_s, 8'hFF, 23'h0}).
  - If exponent indicates exact denorm boundary -> force exponent field to 0 (denormal/zero representation).
- Asserts `out_valid` for one cycle and clears `busy`.

---

## Assumptions & Constraints
- Inputs: `exp ∈ [1..254]` (no zeros/subnormals, no inf/nan)

---

## Verification Notes
Recommended testbench behavior for this handshake design:
- Drive `a/b` and pulse `valid` **synchronously** on clock edges.
- Wait for `out_valid` before sampling `z`.
- Generate only normal operands,

---

