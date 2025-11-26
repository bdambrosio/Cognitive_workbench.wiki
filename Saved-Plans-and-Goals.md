## Saved Plans
Sometimes you don't need to replan from scratch, you just want to execute a debugged workflow.
 - src/saved_plans holds saved plans. you can save any plan you execute. Once it is complete and shows in the *plan* tab, just click save. You can also use any text editor to edit these or create your own, but be careful, the json is brittle and unfriendly. 
 - to see an existing saved plan, just click on it. To run it, just click execute. The goal part of a saved_plan is currently documentation, but in future may be used for failure recovery.
 - saved plans execute in the existing bindings context, so a saved plan can reference a variable it hasn't defined, but that variable must already have a binding in the current context.

## Saved Goals
Sometimes a recurring goal (like get the weather) is one you don't want to type all the time, but the execution environment is variable enough you want the flexibility of using incremental planner every time. src/goals holds these. As above, existing ones are examples or random test goals, make your own!