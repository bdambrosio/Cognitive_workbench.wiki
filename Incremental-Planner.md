# Incremental Planner

The incremental planner uses SGLang's structured generation to interleave reasoning and tool execution, enabling agents to adapt plans based on real-world feedback.

## Overview

Unlike traditional planners that generate complete plans upfront, the incremental planner:
- **Interleaves reasoning and execution**: Plans one step at a time, observes results, then decides next step
- **Adapts to feedback**: Uses tool execution results to refine understanding and adjust course
- **Leverages SGLang KV caching**: Avoids re-tokenizing large context prefixes on each step

## SGLang Integration

### Why SGLang?

SGLang's `@function` decorator enables **incremental token generation** without full context re-transmission:

- **KV Caching**: Large context (e.g., 15k token planning spec) is cached once
- **Incremental Gen**: Each reasoning step adds only a few tokens, reusing cached context
- **Cost Efficiency**: Without KV caching, a typical step with 6 `gen()` calls × 10 steps = 900k tokens. With SGLang, only new tokens are generated.

### Execution Model

The planner uses SGLang's structured generation with:
- `gen()` calls for tool selection, reflection, next task determination
- State persistence across stages via SGLang's `s` object
- Temperature control (`GEN_TEMPERATURE = 0.5`) for consistent generation

## Planning Stages

### Stage 0: Resource Retrieval

Before planning begins, retrieves relevant resources:
- Searches Notes and Collections for goal-relevant information
- Loads similar plans from plan library (if available)
- Provides context to inform initial planning

### Stage 1: Reflection (Optional)

If a previous plan failed or was interrupted:
- Analyzes failure mode (incorrect interpretation, missing affordance, tool limitation, etc.)
- Updates world model with new facts
- Identifies tool insights and retired beliefs
- Determines if retry is warranted

### Stage 2: Tool Selection Loop

For each step (up to `max_steps`, default 16):

1. **THOUGHTS**: Agent reflects on current state and goal
2. **HYPOTHESES**: Generates hypotheses about how to proceed
3. **ASSUMPTION_AUDIT**: Identifies assumptions being made
4. **TOOL_NAME**: Selects tool to execute
5. **TOOL_ARGS_JSON**: Generates tool arguments
6. **Tool Execution**: Executes tool via `executor.execute_action_with_log()`
7. **Result Reflection**: Analyzes tool result
8. **NEXT_TASK**: Determines next step or termination
9. **DONE**: Boolean indicating step completion

### Stage 3: Final Answer

After all steps complete:
- Generates final answer summarizing goal achievement
- Reflects on plan success/failure
- Updates world model with final state

## Tool Catalog

The planner maintains a tool catalog grouped by source:
- **World tools first** (e.g., `#MINECRAFT`)
- **Core infospace tools** (`#INFOSPACE CORE`)

Each tool entry includes:
- `description`: Brief description
- `source`: `"core"` or `"<world_name>"`
- `schema_hint`: JSON schema for arguments
- `type`: `"method"` for method tools

Tools are loaded on-demand: full `Skill.md` content imported when tool is first selected.

## Method Tools

Method tools define **protocols** executed as bounded inner loops:
- Planner interprets protocol steps
- Executes standard tools at each step
- Cannot invoke other method tools (prevents recursion)
- See [[Method-Tools]] for details

## Plan Execution Flow

```
Goal → Stage 0 (Resource Retrieval)
     → Stage 1 (Reflection, if needed)
     → Stage 2 (Tool Selection Loop)
        ├─> Step 1: Select tool → Execute → Reflect
        ├─> Step 2: Select tool → Execute → Reflect
        └─> ... (up to max_steps)
     → Stage 3 (Final Answer)
```

## State Management

### Plan-Local Bindings

Variables (`$var_name`) are bound to resource IDs via `plan_bindings`:
- Variables are plan-local (cleared after plan completes)
- Resources (Notes/Collections) persist across plans
- Pattern: `plan_bindings['$var_name'] = 'Note_123'`

### World Model

Maintains persistent world state:
- Updated during planning based on observations
- Used to inform tool selection and reasoning
- Persists across plans

## Interrupt Handling

The planner safely handles user interrupts:
- Uses `safe_get()` helper to access SGLang state fields
- Returns `'N/A'` for missing fields during logging
- Sets `success = False` if interrupt detected
- Prevents `KeyError` crashes on incomplete steps

## Configuration

**Temperature**: `GEN_TEMPERATURE = 0.5` (global setting for all `gen()` calls)

**Max Steps**: Default 16 steps per plan (configurable via `max_steps` parameter)

**SGLang Runtime**: Must be initialized before planner creation (done in `executive_node.py`)

## Logging

- **Trace File**: `logs/planner_trace_{character_name}.txt` - Full SGLang conversation state
- **Plan Log**: Published to `cognitive/{character}/planning/plan_log` Zenoh topic
- **OpenTelemetry**: Optional tracing of `gen()` calls (if available)

## Best Practices

1. **Keep goals focused**: Single, clear objectives work best
2. **Use tool catalog grouping**: World tools first, then core tools
3. **Leverage resource retrieval**: Stage 0 provides valuable context
4. **Handle failures gracefully**: Reflection stage enables recovery
5. **Monitor step limits**: Adjust `max_steps` if plans consistently hit limit

## Related Documentation

- [[Tools]] - Tool system and uniform return format
- [[Method-Tools]] - Protocol-based method tools
- [[Infospace]] - Memory model (Notes & Collections)
- [[Worlds]] - World integrations and world_state
