# SimTools

The **SimTools** menu contains tools that help you see what happened during a simulation. They use the text in the output windows, so run your model first.

[![SimTools Menu](resources/images/menu_simtools_small.png)](resources/images/menu_simtools.png)

A tool is only available if the output it needs is there. After parallel runs, the tools show the run whose output is in the Normal Output and Trace Output windows. (**Schematic** and **Brain** are not available yet.)

## RuleFlow

**RuleFlow** draws a diagram of the production rules that fired. Each box is a rule, and an arrow from one rule to another means that the second one fired after the first.

[![RuleFlow](resources/images/tool_rule_flow_small.png)](resources/images/tool_rule_flow.png)

This helps to check whether the rules follow the strategy you had in mind. In this example of the Choice Task, the rules for the different response keys are alternatives, and each trial starts again at the first rule.

The diagram is based on the Normal Output window, and needs **PPS Run Messages** to be enabled in **Settings&#10145;Display_Controls** during the run.

> The diagram is much easier to read if [Graphviz](https://graphviz.org/download/) is installed on your computer. This is optional, and EPICpy will use a simpler drawing without it. On Debian/Ubuntu Linux, use `sudo apt install graphviz`.

## Normal Output Map

**Normal Output Map** shows a table of the rules that fired in each trial, with their timing and effects.

[![Normal Output Map](resources/images/tool_normal_output_map_small.png)](resources/images/tool_normal_output_map.png)

- **Cycle** is the 50 ms step in which the rule fired, **Delay** is the time since the start of the trial, and **PostStim** is the time since the stimulus appeared.
- **Add** and **Delete** are the changes to working memory, and **Motor** shows motor commands. You can hide these columns in the **View** menu.
- Yellow rows mark the stimulus and the response. Blue rows are rules that fired more than once in the trial.
- Use the arrow buttons, or the left and right arrow keys, to go to another trial.
- **File&#10145;Export_to_CSV** saves the table for all trials.

To recognize trials, stimuli, and responses, the tool looks for certain rules and clauses. The defaults suit the Choice Task. For your own models, change them in **Edit&#10145;Settings**:

- **Trial Start Rule**: The name of the rule that fires at the start of each trial (default `TRIAL_mfg`). If this doesn't match your rules, the tool reports that no trials were found.
- **Stimulus Onset Pattern** and **Response Pattern**: [Regular expressions](https://docs.python.org/3/library/re.html#regular-expression-syntax) for the clauses that indicate that a stimulus appeared or a response started.

This tool also needs **PPS Run Messages** to be enabled in **Settings&#10145;Display_Controls** during the run, and **PPS Memory Contents** for the stimulus and response rows.

## Process Viewer

**Process Viewer** shows when each of EPIC's processors was active.

[![Process Viewer](resources/images/tool_process_viewer_small.png)](resources/images/tool_process_viewer.png)

It is based on the Trace Output window. Before running the model, use **Settings&#10145;Trace_Settings** to enable tracing for the processors you want to see, e.g., Visual, Auditory, Cognitive, Manual, and Ocular. Processors that weren't traced are missing from the graph.

Use the mouse wheel to zoom, and drag to move the graph. Press `Esc` to close the window.
