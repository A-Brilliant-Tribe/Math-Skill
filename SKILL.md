---
name: math
description: Perform basic arithmetic (addition, subtraction, multiplication, division) on exactly two numeric inputs x and y. Use this skill whenever the user asks to add, subtract, multiply, or divide two numbers, requests a basic calculation between two values, or wants a validated arithmetic result with structured error handling. Trigger even when the request is casual ("what's 12 times 7", "divide these two numbers") as long as it reduces to one operation on two numbers.
license: MIT
---

> **Version:** 1.0.0 (see README.md for the version history).

# Math

A modular arithmetic skill that performs one of four basic operations — addition,
subtraction, multiplication, or division — on exactly two numeric inputs, `x` and `y`.
The skill enforces strict input validation, refuses anything outside its scope, and
always returns a machine-readable JSON result.

## When to use

Use this skill for any request that reduces to a single arithmetic operation on two
numbers. If a request needs more than two operands, a different operation (exponents,
roots, modulo, trigonometry, etc.), or chained expressions, this skill does not apply —
say so plainly rather than stretching the skill beyond its contract.

## Inputs

| Name | Type   | Required | Description         |
|------|--------|----------|---------------------|
| x    | number | Yes      | First numeric input  |
| y    | number | Yes      | Second numeric input |
| operation | string | Yes | One of: `add`, `subtract`, `multiply`, `divide` |

`operation` is how the caller selects which computation to run. It is not an additional
*data* variable — the constraint "only two inputs are allowed" refers to the operands
`x` and `y`. No third operand is ever accepted.

## Constraints

These constraints are the contract. Violating any of them means the skill returns an
error instead of a result:

- `x` and `y` must each be valid, finite numbers (integers or decimals; negatives allowed).
- Exactly two operands are permitted. Reject requests that supply a third number to operate on.
- `operation` must be exactly one of the four supported values.
- Division by zero is not allowed: if `operation` is `divide` and `y == 0`, return an error.
- No additional variables are permitted beyond `x`, `y`, and `operation`.

## Execution rules

Follow these steps in order. Stop and emit an error object the moment validation fails —
do not attempt a computation on invalid input.

1. **Validate inputs.** Confirm `x` and `y` are present and parse to finite numbers, and
   that `operation` is one of the four allowed strings.
2. **Ensure constraints are satisfied.** Confirm only two operands were supplied and no
   extra variables were introduced.
3. **Determine the requested operation** from the `operation` field.
4. **Check operation-specific guards.** For `divide`, confirm `y != 0`.
5. **Perform the computation.**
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
  "inputs": { "x": 4, "y": 6 },
  "result": 10,
  "error": null
}
```

**Error:**

```json
{
  "status": "error",
  "operation": "divide",
  "inputs": { "x": 5, "y": 0 },
  "result": null,
  "error": {
    "code": "DIVISION_BY_ZERO",
    "message": "Division by zero is not allowed."
  }
}
```

### Error codes

| Code               | Condition                                              |
|--------------------|--------------------------------------------------------|
| `INVALID_INPUT`    | `x` or `y` is missing, non-numeric, or not finite      |
| `INVALID_OPERATION`| `operation` is missing or not one of the four allowed  |
| `DIVISION_BY_ZERO` | `operation` is `divide` and `y == 0`                   |
| `TOO_MANY_INPUTS`  | A third operand or extra variable was supplied         |

## Reference implementation

A drop-in implementation lives in `scripts/math.py`. It encodes the validation and
execution rules above and prints the JSON result. Use it for deterministic execution
rather than computing by hand:

```bash
python3 scripts/math.py --operation add --x 4 --y 6
```

## Examples

**Example 1 — addition**
Input: `{ "operation": "add", "x": 4, "y": 6 }`
Output: `{ "status": "success", "operation": "add", "inputs": {"x": 4, "y": 6}, "result": 10, "error": null }`

**Example 2 — subtraction**
Input: `{ "operation": "subtract", "x": 9, "y": 15 }`
Output: `{ "status": "success", "operation": "subtract", "inputs": {"x": 9, "y": 15}, "result": -6, "error": null }`

**Example 3 — multiplication with decimals**
Input: `{ "operation": "multiply", "x": 2.5, "y": 4 }`
Output: `{ "status": "success", "operation": "multiply", "inputs": {"x": 2.5, "y": 4}, "result": 10, "error": null }`

**Example 4 — division**
Input: `{ "operation": "divide", "x": 7, "y": 2 }`
Output: `{ "status": "success", "operation": "divide", "inputs": {"x": 7, "y": 2}, "result": 3.5, "error": null }`

**Example 5 — division by zero (error)**
Input: `{ "operation": "divide", "x": 5, "y": 0 }`
Output: `{ "status": "error", "operation": "divide", "inputs": {"x": 5, "y": 0}, "result": null, "error": {"code": "DIVISION_BY_ZERO", "message": "Division by zero is not allowed."} }`

**Example 6 — non-numeric input (error)**
Input: `{ "operation": "add", "x": "cat", "y": 6 }`
Output: `{ "status": "error", "operation": "add", "inputs": {"x": "cat", "y": 6}, "result": null, "error": {"code": "INVALID_INPUT", "message": "Input x must be a valid finite number."} }`

**Example 7 — unsupported operation (error)**
Input: `{ "operation": "power", "x": 2, "y": 8 }`
Output: `{ "status": "error", "operation": "power", "inputs": {"x": 2, "y": 8}, "result": null, "error": {"code": "INVALID_OPERATION", "message": "Operation must be one of: add, subtract, multiply, divide."} }`

## Validation rules (summary)

- Coerce numeric strings like `"6"` to numbers, but reject anything that does not parse
  to a finite number (`"cat"`, `NaN`, `Infinity`, empty).
- Treat `null`/missing `x` or `y` as `INVALID_INPUT`.
- Operation matching is case-insensitive on input but normalized to lowercase in output.

## Edge cases and failure conditions

- **Division by zero** → `DIVISION_BY_ZERO`, never a result.
- **`0 / y` where y ≠ 0** → valid; result is `0`.
- **Negative operands** → valid; sign rules apply normally.
- **Floating-point results** → return the computed float (e.g. `3.5`); do not silently round.
- **Third operand / extra variable supplied** → `TOO_MANY_INPUTS`.
- **Both inputs invalid** → report the first failing input (`x` before `y`) as `INVALID_INPUT`.
