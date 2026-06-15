# Math Skill

## Overview

**Math** is a modular AI skill that performs a single basic arithmetic operation on
exactly two numeric inputs, `x` and `y`. It is intentionally narrow: it validates its
inputs strictly, performs one of four operations, and returns a structured,
machine-readable result. Anything outside that contract is rejected with a clear error
rather than guessed at.

## Purpose

Perform basic arithmetic — addition, subtraction, multiplication, and division — on two
numbers, with predictable validation and error handling suitable for use as a building
block inside larger automated workflows.

## Features / Capabilities

- **Addition** of two numbers (`x + y`)
- **Subtraction** of two numbers (`x - y`)
- **Multiplication** of two numbers (`x * y`)
- **Division** of two numbers (`x / y`), with division-by-zero protection
- Strict input validation (numbers only, exactly two operands)
- Consistent JSON output for both success and error cases

## Input Specification

| Name      | Type   | Required | Description                                        |
|-----------|--------|----------|----------------------------------------------------|
| x         | number | Yes      | First numeric input                                |
| y         | number | Yes      | Second numeric input                               |
| operation | string | Yes      | One of `add`, `subtract`, `multiply`, `divide`     |

> `operation` selects the computation. The "only two inputs" rule refers to the
> operands `x` and `y`; no third operand is ever accepted.

## Execution Flow

1. **Validate inputs** — confirm `x` and `y` are finite numbers and `operation` is supported.
2. **Check constraints** — confirm exactly two operands and no extra variables.
3. **Determine the operation** — read the `operation` field.
4. **Operation guard** — for division, confirm the divisor `y` is not zero.
5. **Compute** — perform the arithmetic.
6. **Return result** — emit the success object.
7. **Return error** — if any validation step fails, emit the error object instead.

## Output Format

Every response is a single JSON object.

**Success:**

```json
{
  "status": "success",
  "operation": "multiply",
  "inputs": { "x": 3, "y": 4 },
  "result": 12,
  "error": null
}
```

**Error:**

```json
{
  "status": "error",
  "operation": "divide",
  "inputs": { "x": 8, "y": 0 },
  "result": null,
  "error": {
    "code": "DIVISION_BY_ZERO",
    "message": "Division by zero is not allowed."
  }
}
```

## Examples

| Operation  | Input (x, y)   | Result |
|------------|----------------|--------|
| add        | 4, 6           | 10     |
| subtract   | 9, 15          | -6     |
| multiply   | 2.5, 4         | 10     |
| divide     | 7, 2           | 3.5    |
| divide     | 5, 0           | error: `DIVISION_BY_ZERO` |
| add        | "cat", 6       | error: `INVALID_INPUT`    |

Run the bundled implementation directly:

```bash
python3 scripts/math.py --operation add --x 4 --y 6
# {"status": "success", "operation": "add", "inputs": {"x": 4.0, "y": 6.0}, "result": 10.0, "error": null}
```

## Error Handling

| Code               | When it occurs                                              |
|--------------------|------------------------------------------------------------|
| `INVALID_INPUT`    | `x` or `y` is missing, non-numeric, or not finite          |
| `INVALID_OPERATION`| `operation` is missing or not one of the four supported    |
| `DIVISION_BY_ZERO` | `operation` is `divide` and the divisor `y` equals `0`     |
| `TOO_MANY_INPUTS`  | A third operand or any extra variable was supplied         |

When an error occurs, `result` is `null` and the `error` object describes the cause. The
skill never returns a partial or guessed result after a validation failure.

## Versioning

This project follows [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`).

| Version | Date       | Notes                                             |
|---------|------------|---------------------------------------------------|
| 1.0.0   | 2026-06-16 | Initial release: add, subtract, multiply, divide. |

- **MAJOR** — breaking changes to inputs, output schema, or behavior.
- **MINOR** — backward-compatible feature additions.
- **PATCH** — backward-compatible fixes and clarifications.

## License

Released under the MIT License. See [`LICENSE.txt`](./LICENSE.txt) for the full terms,
including the **Terms and Conditions for Use, Reproduction, and Distribution**.
