# Math Skill

## Overview

**Math** is a modular AI skill that performs a single basic arithmetic operation on
exactly three numeric inputs, `x`, `y`, and `z`. It is intentionally narrow: it validates
its inputs strictly, performs one of four operations across the three values, and returns
a structured, machine-readable result. Anything outside that contract is rejected with a
clear error rather than guessed at.

## Purpose

Perform basic arithmetic — addition, subtraction, multiplication, and division — across
three numbers, with predictable validation and error handling suitable for use as a
building block inside larger automated workflows.

## Features / Capabilities

- **Addition** of three numbers (`x + y + z`)
- **Subtraction** of three numbers (`x - y - z`)
- **Multiplication** of three numbers (`x * y * z`)
- **Division** of three numbers (`x / y / z`), with division-by-zero protection on every divisor
- Strict input validation (numbers only, exactly three operands)
- Consistent JSON output for both success and error cases

> Operations are applied left-to-right: `((x op y) op z)`.

## Input Specification

| Name      | Type   | Required | Description                                        |
|-----------|--------|----------|----------------------------------------------------|
| x         | number | Yes      | First numeric input                                |
| y         | number | Yes      | Second numeric input                               |
| z         | number | Yes      | Third numeric input                                |
| operation | string | Yes      | One of `add`, `subtract`, `multiply`, `divide`     |

> `operation` selects the computation. The "only three inputs" rule refers to the
> operands `x`, `y`, and `z`; no fourth operand is ever accepted.

## Execution Flow

1. **Validate inputs** — confirm `x`, `y`, and `z` are finite numbers and `operation` is supported.
2. **Check constraints** — confirm exactly three operands and no extra variables.
3. **Determine the operation** — read the `operation` field.
4. **Operation guard** — for division, confirm neither divisor (`y`, `z`) is zero.
5. **Compute** — perform the arithmetic left-to-right.
6. **Return result** — emit the success object.
7. **Return error** — if any validation step fails, emit the error object instead.

## Output Format

Every response is a single JSON object.

**Success:**

```json
{
  "status": "success",
  "operation": "multiply",
  "inputs": { "x": 3, "y": 4, "z": 2 },
  "result": 24,
  "error": null
}
```

**Error:**

```json
{
  "status": "error",
  "operation": "divide",
  "inputs": { "x": 8, "y": 0, "z": 2 },
  "result": null,
  "error": {
    "code": "DIVISION_BY_ZERO",
    "message": "Division by zero is not allowed."
  }
}
```

## Examples

| Operation  | Input (x, y, z) | Result |
|------------|-----------------|--------|
| add        | 4, 6, 5         | 15     |
| subtract   | 20, 6, 5        | 9      |
| multiply   | 2.5, 4, 2       | 20     |
| divide     | 24, 2, 3        | 4      |
| divide     | 5, 2, 0         | error: `DIVISION_BY_ZERO` |
| add        | "cat", 6, 5     | error: `INVALID_INPUT`    |

Run the bundled implementation directly:

```bash
python3 scripts/math.py --operation add --x 4 --y 6 --z 5
# {"status": "success", "operation": "add", "inputs": {"x": 4.0, "y": 6.0, "z": 5.0}, "result": 15.0, "error": null}
```

## Error Handling

| Code               | When it occurs                                                  |
|--------------------|-----------------------------------------------------------------|
| `INVALID_INPUT`    | `x`, `y`, or `z` is missing, non-numeric, or not finite         |
| `INVALID_OPERATION`| `operation` is missing or not one of the four supported         |
| `DIVISION_BY_ZERO` | `operation` is `divide` and a divisor (`y` or `z`) equals `0`   |
| `TOO_MANY_INPUTS`  | A fourth operand or any extra variable was supplied             |

When an error occurs, `result` is `null` and the `error` object describes the cause. The
skill never returns a partial or guessed result after a validation failure.

## Versioning

This project follows [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`).

| Version | Date       | Notes                                                             |
|---------|------------|-------------------------------------------------------------------|
| 2.0.0   | 2026-06-16 | Added required third operand `z`; operations now span x, y, z.    |
| 1.0.0   | 2026-06-16 | Initial release: add, subtract, multiply, divide on x and y.      |

- **MAJOR** — breaking changes to inputs, output schema, or behavior.
- **MINOR** — backward-compatible feature additions.
- **PATCH** — backward-compatible fixes and clarifications.

> **Note:** v2.0.0 is a breaking change — `z` is now required, so calls that previously
> supplied only `x` and `y` must be updated to include a third operand.

## License

Released under the MIT License. See [`LICENSE.txt`](./LICENSE.txt) for the full terms,
including the **Terms and Conditions for Use, Reproduction, and Distribution**.
