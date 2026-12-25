# Task 01: Specify Logic (Digital Controller, simulated)

A fictional practice case. All data is synthetic.

## Specification
Inputs: `reset`, `enable`, `input_a`, `input_b` (1 bit each). Output: 1 bit.

**Y = ~reset & enable & input_a & input_b**

| Priority | Condition | Output |
|---|---|---|
| 1 | reset = 1 | 0 |
| 2 | enable = 0 | 0 |
| 3 | otherwise | input_a AND input_b |

Full 16-row table: [output/truth-table.md](output/truth-table.md)

## Clock and reset assumptions
The practice data has no clock and no timing information. These are my design decisions, not facts from the data.

- The truth table describes combinational behaviour.
- If the output is registered, it uses a single clock and updates on the rising edge.
- Reset is active-high (rows with reset=1 all give 0) and synchronous. It takes effect at the next rising edge.
- Before the first rising edge the registered output is unknown. Apply reset through at least one edge at start-up.
- Inputs are assumed synchronous to the clock and to meet setup and hold times.

## Input rules
Every field except `case_id` must be 0 or 1. Missing values are rejected, never filled in. reset=1 requires expected_output=0.

## Workflow (original to output)
1. `data/original/` holds the supplied CSV files, unchanged.
2. `run.py` checks the practice data: 16 rows, all 16 input combinations, valid values.
3. It simulates `src/controller.v` with `tb/tb_controller.v`.
4. It writes the truth table and validation results to `output/`, and logs to `evidence/`.

No practice values were changed.

## Setup and run
Needs Python 3 and Icarus Verilog (tested with 12.0).

    python3 run.py

## Validation
See [output/validation-results.csv](output/validation-results.csv). T02 and T03 use synthetic files in `data/synthetic/`. The simulation log also checks that reset does not act before the clock edge. The test IDs T01 to T03 are not the same as the practice `case_id` values.

## Limitations
- RTL simulation only: no synthesis, timing analysis or hardware test.
- Unknown (X/Z) inputs, metastability and clock-domain crossing are not covered.
- Missing-input and constraint checks are done by the Python validator, not the hardware.
- The logic was inferred from the practice data, which covers all 16 input combinations.
