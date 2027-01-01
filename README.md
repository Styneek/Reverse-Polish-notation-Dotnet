# RPN Calculator

Evaluates integer expressions in Reverse Polish Notation. New operators and number formats are added as new classes, without changing the evaluator.

**Stack:** C#, .NET 10, NUnit

## Examples

| Expression | Result |
| --- | --- |
| `#BA D13 +` | 199 |
| `B101 !` | 120 |
| `5 0 /` | `DivideByZeroException` |
| `1 2` | `InvalidOperationException` |

- **Numbers:** decimal (`12` or `D12`), binary (`B101`), hexadecimal (`#AB`)
- **Operators:** `+`, `-`, `*`, `/`, `ABS`, `!`

## Design

- `Rpn` splits the input and runs the calculation on a stack.
- Each operator implements `IOperator` and is listed in `OperatorRegistry`.
- Each number format implements `INumberFormat` and is listed in `NumberFormatRegistry`.

To add a power operator, for example, write one class and add it to the registry.

## Run the tests

```bash
git clone https://github.com/Styneek/Reverse-Polish-notation-Dotnet.git
cd Reverse-Polish-notation-Dotnet
dotnet test RPN/RPN.sln
```

Requires the .NET 10 SDK.

University project, built test-first from a task and starter code by Tomasz Borzyszkowski (see `LICENSE`).
