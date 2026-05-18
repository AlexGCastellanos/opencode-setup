---
name: model-selector
description: Use when the user asks which model to choose for a task, wants to compare models, or needs a recommendation on model selection based on task type (planning vs execution) and complexity (high/medium/low). Covers model recommendation, model comparison, model selection, best model for planning, best model for coding.
---

# Model Selector

Recommends which model to use based on task type (planning vs execution) and complexity level. The available models are:

| Model ID              | Family        | Best for                              |
|-----------------------|---------------|---------------------------------------|
| `GLM-5`               | GLM           | Simple tasks, fast responses          |
| `GLM-5.1`             | GLM           | Medium complexity, balanced           |
| `Kimi K2.5`           | Kimi          | Medium planning/coding                |
| `Kimi K2.6`           | Kimi          | High complexity reasoning             |
| `MiMo-V2.5`           | MiMo          | Simple, low-cost tasks                |
| `MiMo-V2.5-Pro`       | MiMo          | Simple/medium coding                  |
| `MiniMax M2.5`        | MiniMax       | Simple tasks, low latency             |
| `MiniMax M2.7`        | MiniMax       | Medium complexity, good balance       |
| `Qwen3.5 Plus`        | Qwen          | High complexity, strong reasoning     |
| `Qwen3.6 Plus`        | Qwen          | High complexity, latest Qwen          |
| `DeepSeek V4 Pro`     | DeepSeek      | Top-tier reasoning and coding         |
| `DeepSeek V4 Flash`   | DeepSeek      | Fast coding, good quality/speed ratio |

## Decision Matrix

### Planning (reasoning, architecture, design)

Use the **plan** agent if one is configured. Otherwise, select models by complexity:

| Complexity | Primary pick                       | Fallback                          |
|------------|------------------------------------|-----------------------------------|
| **High**   | `DeepSeek V4 Pro`, `Qwen3.6 Plus`  | `Kimi K2.6`, `Qwen3.5 Plus`      |
| **Medium** | `GLM-5.1`, `Kimi K2.5`             | `MiniMax M2.7`                   |
| **Low**    | `GLM-5`, `MiMo-V2.5`               | `MiniMax M2.5`                   |

- **High complexity**: multi-step logic, system architecture, cross-module design, ambiguous requirements, large codebase changes.
- **Medium complexity**: feature-level design, refactoring plans, moderate inter-dependencies.
- **Low complexity**: single-function changes, straightforward fixes, well-scoped tasks.

### Execution / Coding (implementing a defined plan)

Use the **build** agent if one is configured. Otherwise, select models by plan complexity and speed needs:

| Complexity | Precision priority                 | Speed priority                      |
|------------|------------------------------------|-------------------------------------|
| **High**   | `DeepSeek V4 Pro`, `Qwen3.6 Plus`  | `DeepSeek V4 Flash`, `Kimi K2.6`   |
| **Medium** | `Kimi K2.6`, `GLM-5.1`             | `DeepSeek V4 Flash`, `MiniMax M2.7` |
| **Low**    | `MiMo-V2.5-Pro`, `MiniMax M2.7`    | `DeepSeek V4 Flash`, `MiMo-V2.5`   |

### Quick Reference

- **Golden standard (highest quality)**: `DeepSeek V4 Pro`
- **Best speed/quality tradeoff**: `DeepSeek V4 Flash`
- **Budget/simple tasks**: `MiMo-V2.5` or `MiniMax M2.5`

## How to apply the recommendation

1. Identify whether the task is planning or execution.
2. Determine complexity: high, medium, or low (use the descriptions above).
3. Decide whether precision or speed matters more right now.
4. Pick the model from the corresponding table cell.

When recommending a model to the user, explain *why* based on the task characteristics, not just the table.
