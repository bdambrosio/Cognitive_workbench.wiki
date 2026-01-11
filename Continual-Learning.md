If you look at the planning trace from a goal, it will seem verbose and loaded with meta inferences.

There are a couple of reasons why I think this is worth the pbly 2-3x slowdown it entails.

- It improves performance - the benchmark results have noticeably improved - presumably meta-inferences like HYPOTHESES and AUDIT cause the llm to revisit its assumptions?

- Support for 'continual learning' - there are a growing number of analyses that take a compressed form of the trace, without all the prompt text, analyze it, and add information to improve future performance. 
    - look in scenarios/<world_name>/world_model.json or tool_model.json, for example. Note neither is populated until the agent has attempted at least one goal in that world, and they are updated after each goal.
    - world_model is currently loaded into planner context, tool_model is not, yet. As I've said, this is a lab workbench for experiments, not a finished production tool.

**BTW - want to see such planner traces yourself? 
- run python3 format_prompt.py in src/ directory (and in the venv, of course).
- near the bottom you will see a 'load trace section' button. Click it. leave the combo box that pops up set to 1 and click ok. 
- this will load the last goal trace into the main window. Traces usually show decently formatted, but it never hurts to click Format Text to properly line-break the display. 
- this is my go-to tool for inspection, I use it with VSCode breakpoint trace variables, traces, ...