---
name: math
description: Perform basic arithmetic (addition, subtraction, multiplication, division) on exactly three numeric inputs x, y, and z. Use this skill whenever the user asks to add, subtract, multiply, or divide a set of three numbers, requests a basic calculation across three values, or wants a validated arithmetic result with structured error handling. Trigger even when the request is casual ("what's 2 times 3 times 4", "divide these three numbers") as long as it reduces to one operation applied across three numbers.
license: MIT
---

> **Version:** 2.0.0 (see README.md for the version history).

# Math

A modular arithmetic skill that performs one of four basic operations — addition,
subtraction, multiplication, or division — on exactly three numeric inputs, `x`, `y`,
and `z`. The chosen operation is applied left-to-right across the operands —
`((x op y) op z)` — so `subtract` gives `x - y - z` and `divide` gives `x / y / z`.
The skill enforces strict input validation, refuses anything outside its scope, and
always returns a machine-readable JSON result.

## When to use

Use this skill for any request that reduces to a single arithmetic operation applied
across three numbers. If a request needs a different count of operands, a different
operation (exponents, roots, modulo, trigonometry, etc.), or chained mixed expressions,
this skill does not apply — say so plainly rather than stretching the skill beyond its
contract.

## Inputs

| Name | Type   | Required | Description         |
|------|--------|----------|---------------------|
| x    | number | Yes      | First numeric input  |
| y    | number | Yes      | Second numeric input |
| z    | number | Yes      | Third numeric input  |
| operation | string | Yes | One of: `add`, `subtract`, `multiply`, `divide` |

`operation` is how the caller selects which computation to run. It is not an additional
*data* variable — the constraint "only three inputs are allowed" refers to the operands
`x`, `y`, and `z`. No fourth operand is ever accepted.

## Constraints

These constraints are the contract. Violating any of them means the skill returns an
error instead of a result:

- `x`, `y`, and `z` must each be valid, finite numbers (integers or decimals; negatives allowed).
- Exactly three operands are permitted. Reject requests that supply a fourth number to operate on.
- `operation` must be exactly one of the four supported values.
- Division by zero is not allowed: if `operation` is `divide` and either divisor (`y` or `z`) equals `0`, return an error.
- No additional variables are permitted beyond `x`, `y`, `z`, and `operation`.

## Execution rules

Follow these steps in order. Stop and emit an error object the moment validation fails —
do not attempt a computation on invalid input.

1. **Validate inputs.** Confirm `x`, `y`, and `z` are present and parse to finite numbers,
   and that `operation` is one of the four allowed strings.
2. **Ensure constraints are satisfied.** Confirm only three operands were supplied and no
   extra variables were introduced.
3. **Determine the requested operation** from the `operation` field.
4. **Check operation-specific guards.** For `divide`, confirm both `y != 0` and `z != 0`.
5. **Perform the computation** left-to-right: `((x op y) op z)`.
6. **Return the result** as the JSON success object below.
7. **Return an error** (using the JSON error object below) if any step from 1–4 fails.

## Output format

Always respond with a single JSON object. Never wrap it in prose when a machine-readable
result is requested.

**Success:**

```json
{
  "status": "success",
  "operation": "add",
  "inputs": { "x": 4, "y": 6, "z": 5 },
  "result": 15,
  "error": null
}
```

**Error:**

```json
{
  "status": "error",
  "operation": "divide",
  "inputs": { "x": 5, "y": 2, "z": 0 },
  "result": null,
  "error": {
    "code": "DIVISION_BY_ZERO",
    "message": "Division by zero is not allowed."
  }
}
```

### Error codes

| Code               | Condition                                                      |
|--------------------|----------------------------------------------------------------|
| `INVALID_INPUT`    | `x`, `y`, or `z` is missing, non-numeric, or not finite        |
| `INVALID_OPERATION`| `operation` is missing or not one of the four allowed          |
| `DIVISION_BY_ZERO` | `operation` is `divide` and a divisor (`y` or `z`) equals `0`  |
| `TOO_MANY_INPUTS`  | A fourth operand or extra variable was supplied                |

## Reference implementation

A drop-in implementation lives in `scripts/math.py`. It encodes the validation and
execution rules above and prints the JSON result. Use it for deterministic execution
rather than computing by hand:

```bash
python3 scripts/math.py --operation add --x 4 --y 6 --z 5
```

## Examples

**Example 1 — addition**
Input: `{ "operation": "add", "x": 4, "y": 6, "z": 5 }`
Output: `{ "status": "success", "operation": "add", "inputs": {"x": 4, "y": 6, "z": 5}, "result": 15, "error": null }`

**Example 2 — subtraction (left-to-right: x - y - z)**
Input: `{ "operation": "subtract", "x": 20, "y": 6, "z": 5 }`
Output: `{ "status": "success", "operation": "subtract", "inputs": {"x": 20, "y": 6, "z": 5}, "result": 9, "error": null }`

**Example 3 — multiplication with decimals**
Input: `{ "operation": "multiply", "x": 2.5, "y": 4, "z": 2 }`
Output: `{ "status": "success", "operation": "multiply", "inputs": {"x": 2.5, "y": 4, "z": 2}, "result": 20, "error": null }`

**Example 4 — division (left-to-right: x / y / z)**
Input: `{ "operation": "divide", "x": 24, "y": 2, "z": 3 }`
Output: `{ "status": "success", "operation": "divide", "inputs": {"x": 24, "y": 2, "z": 3}, "result": 4, "error": null }`

**Example 5 — division by zero (error)**
Input: `{ "operation": "divide", "x": 5, "y": 2, "z": 0 }`
Output: `{ "status": "error", "operation": "divide", "inputs": {"x": 5, "y": 2, "z": 0}, "result": null, "error": {"code": "DIVISION_BY_ZERO", "message": "Division by zero is not allowed."} }`

**Example 6 — non-numeric input (error)**
Input: `{ "operation": "add", "x": "cat", "y": 6, "z": 5 }`
Output: `{ "status": "error", "operation": "add", "inputs": {"x": "cat", "y": 6, "z": 5}, "result": null, "error": {"code": "INVALID_INPUT", "message": "Input x must be a valid finite number."} }`

**Example 7 — unsupported operation (error)**
Input: `{ "operation": "power", "x": 2, "y": 8, "z": 3 }`
Output: `{ "status": "error", "operation": "power", "inputs": {"x": 2, "y": 8, "z": 3}, "result": null, "error": {"code": "INVALID_OPERATION", "message": "Operation must be one of: add, subtract, multiply, divide."} }`

## Validation rules (summary)

- Coerce numeric strings like `"6"` to numbers, but reject anything that does not parse
  to a finite number (`"cat"`, `NaN`, `Infinity`, empty).
- Treat `null`/missing `x`, `y`, or `z` as `INVALID_INPUT`.
- Operation matching is case-insensitive on input but normalized to lowercase in output.

## Edge cases and failure conditions

- **Division by zero (either divisor)** → `DIVISION_BY_ZERO`, never a result.
- **`0 / y / z` where y, z ≠ 0** → valid; result is `0`.
- **Negative operands** → valid; sign rules apply normally.
- **Floating-point results** → return the computed float (e.g. `3.5`); do not silently round.
- **Fourth operand / extra variable supplied** → `TOO_MANY_INPUTS`.
- **Multiple inputs invalid** → report the first failing input in `x` → `y` → `z` order as `INVALID_INPUT`.
