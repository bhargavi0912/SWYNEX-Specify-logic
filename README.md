# SWYNEX-Specify-logic

**Task 1: Specify logic** — VLSI Design Internship (SWYNEX Technologies)  
**Project:** Digital Controller (simulated, synthetic practice case)

---

## 1. Logic Specification & Clock/Reset Assumptions

* **Module Name:** `digital_controller`
* **Logic Equation:** `output = ~reset & enable & input_a & input_b`

### Inputs & Outputs (1-bit active-high binary)
* **`reset` (input):** Active-high control reset (`1` forces `output` to `0`, overriding `enable`, `input_a`, and `input_b`).
* **`enable` (input):** Active-high gate enable (`0` forces `output` to `0`).
* **`input_a`, `input_b` (inputs):** 1-bit data inputs (both must be `1` when enabled and not in reset to assert `output`).
* **`expected_output` (output):** 1-bit binary result.

### Clock & Reset Assumptions
* **Combinational Baseline:** The supplied `practice-data.csv` contains 16 stateless combinations with no clock column, so the truth table specifies pure combinational behavior.
* **Clocked Implementation Assumption (for Task 2 RTL):** In a synchronous digital controller, inputs are sampled on the rising edge of `clk` (`posedge clk`), and `reset` is assumed to be **synchronous, active-high** (forcing `output <= 0` on the next rising clock edge when `reset == 1`).

### Limitations
* All data is synthetic and fictional (`case_id`: `T01`–`T16`).
* No clock period, setup/hold timing constraints, propagation delay, or multi-bit bus widths are defined in Task 1.

---

## 2. Complete Truth Table (`practice-data.csv`)

| case_id | reset | enable | input_a | input_b | expected_output |
| :--- | :---: | :---: | :---: | :---: | :---: |
| T01 | 0 | 0 | 0 | 0 | 0 |
| T02 | 0 | 0 | 0 | 1 | 0 |
| T03 | 0 | 0 | 1 | 0 | 0 |
| T04 | 0 | 0 | 1 | 1 | 0 |
| T05 | 0 | 1 | 0 | 0 | 0 |
| T06 | 0 | 1 | 0 | 1 | 0 |
| T07 | 0 | 1 | 1 | 0 | 0 |
| **T08** | **0** | **1** | **1** | **1** | **1** |
| T09 | 1 | 0 | 0 | 0 | 0 |
| T10 | 1 | 0 | 0 | 1 | 0 |
| T11 | 1 | 0 | 1 | 0 | 0 |
| T12 | 1 | 0 | 1 | 1 | 0 |
| T13 | 1 | 1 | 0 | 0 | 0 |
| T14 | 1 | 1 | 0 | 1 | 0 |
| T15 | 1 | 1 | 1 | 0 | 0 |
| T16 | 1 | 1 | 1 | 1 | 0 |

---

## 3. Validation Cases (`validation-template.csv`)

| test_id | test_case | expected | observed | pass_fail | evidence |
| :--- | :--- | :--- | :--- | :---: | :--- |
| T01 | Normal input (`reset=0, enable=1, input_a=1, input_b=1` — ref `T08`) | `output = 1` | `output = 1` | PASS | Matches `practice-data.csv` row `T08` and equation `~reset & enable & input_a & input_b = 1` |
| T02 | Missing or empty input (synthetic test: `reset=0, enable=1, input_a="", input_b=1`) | Flag as invalid / undefined (`X`); do not silently replace with `0` | Missing value detected in `input_a`; flagged for review | PASS | Synthetic edge case documented per Learning Guide rule: do not silently replace missing values |
| T03 | Constraint violation (synthetic test: `reset=2, enable=1, input_a=1, input_b=1` — non-binary value) | Reject as out-of-range (inputs must be strictly `0` or `1`) | Input `reset=2` rejected by binary domain constraint check | PASS | Violates documented 1-bit binary `{0, 1}` constraint |

---

## 4. Repository Files

* `practice-data.csv` — Original supplied 16-row synthetic input dataset.
* `data-dictionary.csv` — Field definitions and meaning/unit reference.
* `validation-template.csv` — Completed validation test log with expected vs. observed results.
* `README.md` — Logic specification, assumptions, truth table, validation summary, and limitations.
