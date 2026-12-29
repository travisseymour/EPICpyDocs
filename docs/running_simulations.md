# Running Simulations

This page describes how to run several simulations at once, and what happens to their data. For the options that determine how long a simulation runs and how often the windows are updated, see [Running/Managing Simulations](epicinterface_options.md#runningmanaging-simulations).

## Run Menu

[![Run Menu](resources/images/menu_run_small.png)](resources/images/menu_run.png)

- **Allow Parallel Runs**: If checked, runs with several parameter strings are done at the same time. See [below](#parallel-and-sequential-runs).
- **Overwrite Previous Data**: If checked, the data of earlier runs is deleted when a new run starts. See [below](#simulation-data).
- **Run Settings**: Opens the [Run Settings](epicinterface_options.md#runningmanaging-simulations) dialog.
- **Run**: Starts the simulation, or continues it if it is paused.
- **Run One Step**: Runs a single 50 ms step.
- **Pause** and **Stop**: Interrupt the simulation. A paused simulation can be continued, a stopped one can't.
- **Delete Datafile**: Deletes the device's data file.

The first two settings are on by default, and are remembered separately for each device.

## Running Several Parameter Strings

The **Device Parameter String** in **Run&#10145;Run_Settings** tells the device what to simulate. What it contains depends on the device. For the Choice Task it is the number of trials, the number of colors, the difficulty, and a note, e.g.:

```text
10 4 Easy Draft
```

Use square brackets to list alternatives, separated by `|`. EPICpy does a run for each combination. For example, this leads to 6 runs, 3 for each difficulty:

```text
10 4 [Easy|Hard] [r1|r2|r3]
```

If you selected several rule files in **File&#10145;Compile_Rules**, all combinations are run for each rule file.

## The Parameter Grid

If the runs you need aren't simply all combinations, choose **Multiple** instead of **Single** in **Run&#10145;Run_Settings**, and enter them in the grid:

[![Parameter Grid](resources/images/dialog_run_settings_grid_small.png)](resources/images/dialog_run_settings_grid.png)

- **Add** creates a new row, **Delete** removes the selected rows, and **Clear** removes all rows.
- **Rule** is the rule file to use. A `*` stands for the currently loaded rule file. Double-click it to choose another file, or cancel the file dialog to go back to `*`.
- **Parameter String** can be edited by double-clicking it. It can contain alternatives in square brackets as well.
- **Enabled** determines whether the row is included when you choose **Run&#10145;Run**, so you can skip rows without deleting them.

The grid is saved with the device. In the example above, the first three rows lead to 4 runs, and the last row is skipped.

## Parallel and Sequential Runs

If **Run&#10145;Allow_Parallel_Runs** is checked, the runs described above are done at the same time in separate processes. This is usually much faster when there are many or long runs.

- The view windows are not updated during parallel runs. The status bar shows how many runs have finished.
- Afterwards, the Info Output window lists the result of each run and the total time. The Normal Output and Trace Output windows only show the output of one of the runs.
- **Stop** cancels the remaining runs. Parallel runs can't be paused.

If it isn't checked, the runs are done one after another.

A single run is always done in the normal way, whatever the setting. To watch your model in the view windows, use a parameter string without alternatives.

## Simulation Data

Devices usually save their data in a file called `data_output.csv`, in the device's folder. The data of all runs you start together ends up in the same file.

What happens to data that was already there depends on **Run&#10145;Overwrite_Previous_Data**:

- If it is checked (the default), the data file is deleted each time you choose **Run&#10145;Run**. **To keep your data, uncheck this setting or copy the file first.**
- If it is not checked, new data is added to the end of the file. Use this to combine runs that you start separately.

## Checking Your Installation

Use the items in **Help&#10145;Tests** to check whether EPICpy works properly on your computer. They run a copy of the Choice Task and open a summary of the results in your web browser.

- **Standard Run**: Runs the task without encoders.
- **Encoder Run**: Runs the task with a visual encoder that sometimes confuses colors, so the accuracy should be below 100%.
- **All Runs**: Does both.

The tests use a folder called `EPICpy` in your Documents folder, so they don't affect your own devices and data. If a device was loaded, it is loaded again when the tests are finished.
