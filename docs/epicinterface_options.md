# EPICpy Interface Options, Settings, and Commands

When you first run EPICpy, the graphical user interface (GUI) should look like this:

[![EPIC GUI Initial](resources/images/epicpy_gui_clean_small.png)](resources/images/epicpy_gui_clean.png)

<!--
TODO: Let's keep this here in case MacOS users complain and ask for this to return
EPICpy's menu will be found atop the **Normal Output Window** for most platforms, but for MacOS, the menu will be attached to the top of the screen rather than the top of the Normal Output Window. In some cases, you might not see the top-screen menu on MacOS until after you have mouse-clicked inside the Normal Output Window at least once.
-->

## File Menu

[![File Menu](resources/images/menu_file_small.png)](resources/images/menu_file.png)

- **Load Device**: Presents a file dialog that allows you to select and load an EPICpy "Device File". Device files define a particular virtual task and are coded in Python.
- **Compile Rules**: Presents a file dialog that allows you to select and load an EPICpy "Production Rule" text file. Production Rules are written in IF-THEN style according to the Parsimonious Production Rule System [(Covrigaru & Kieras 1995)](resources/articles/CovrigaruKieras1987_ONR_TR26.pdf). The verb "Compile" indicates that after loading this file, EPIC will attempt to evaluate the rules and use them to construct a rule network. Any errors in the rule syntax will be noted in the Normal Output Window.
- **Recompile Rules**: Compiles the most recently production rule file to have been successfully compiled.
- **Load/Unload Visual/Auditory Encoder**: Loads or removes an optional [perceptual encoder](epicpysimcomponents.md#perceptual-encoders). Encoders are remembered, and reloaded with the device, until you unload them.
- **Load Recent Device**: Lists the devices you used recently. Choosing one loads it along with the rules and encoders last used with it. Use **Clear Recent Devices** to empty the list.
- **Export Normal/Trace/Stats Output**: Opens a file-save dialog allowing the contents of the Normal-, Trace-, or Stats-Window to be stored as a file on disk. Normal and Trace Output are saved as text (`.txt`), and Stats Output is saved as a web page (`.html`).

## Finding Text

To search the Normal Output or Trace Output window, click inside it and use these keys, or right-click it and choose the command:

- **Find** (`Ctrl+F`): Opens a search dialog. All matches are highlighted, and earlier searches are remembered.
- **Find Next** (`F3`) and **Find Previous** (`Shift+F3`): Move to the next or previous match.
- **Go to Line** (`Ctrl+G`): Moves to a line number. Choose **Show Line Numbers** in the right-click menu to see them.

On MacOS, use `Cmd` instead of `Ctrl`.

## Settings Menu

[![Settings Menu](resources/images/menu_settings_small.png)](resources/images/menu_settings.png)

### Trace Settings Dialog 

[![Trace Settings Dialog](resources/images/dialog_trace_settings_small.png)](resources/images/dialog_trace_settings.png)
 
This dialog allows detailed tracing of various EPIC processors' information during simulation. Relevant output is printed to the Trace Output Window.

### Display Controls Dialog

[![Display Controls Dialog](resources/images/dialog_display_controls_small.png)](resources/images/dialog_display_controls.png)

- **PPS Memory Contents**: Prints EPIC Working Memory (WM) contents to the Normal Output Window during simulation runs.
- **PPS Run Messages**: Prints information about which Production Rules fire during simulation runs, as well as the relevant WM elements that match rules that fired (called "rule bindings").
- **PPS Compiler Messages**: Prints extra diagnostic information when (re)compiling production rules.
- **Spatial scale pixels/degree**: Magnification factor for view windows. Larger values zoom in, smaller values zoom out.
- **Show Model Parameter Before Each Run**: Does as the name suggests, can be useful when saving Normal Output Window content to have an indication of the corresponding EPIC parameterization. If you are new to EPIC modelling, you should study this output -- the defaults may or may not be relevant for your task, although care should be taken before changing EPIC parameters without sufficient cause.
- **Allow device to draw view underlay images**: It is possible for devices to specify images the draw underneath normal Visual- or Auditory View content. This toggle allows such drawing to be enabled/disabled without altering the device code. Images need to be placed in a folder next to the device called **images**. Images will only be shown if this setting is ON *and* the task device explicitly calls for them to be drawn.
- **Compiler Details**: Currently does nothing.
- **Run Details**: Prints detailed information about the operation of PPS during simulation runs. Not often useful for most modellers, but can be useful for investigating why complex rules are or are not firing.
- **Center Dot**: Toggles the drawing of a small dot on Visual Views to indicate where the center of the view is as other objects move around.
- **If a runtime exception occurs during simulation, show full traceback?**: Shows the full Python error trace when a device or encoder causes an error during a run. Useful when writing devices and encoders.
- **Calibration Grid**: Toggles the drawing of a grid overlay across each of the View windows (may slow down simulation on some systems).

### Rule Break Settings Dialog

[![Rule Break Settings Dialog](resources/images/dialog_rule_break_settings_small.png)](resources/images/dialog_rule_break_settings.png)

This dialog shows a toggle for each rule in the current ruleset. Checking a rule will cause the simulation to halt when it fires. The entire rule-break facility can be toggled with the topmost checkbox without altering which individual rules are selected.

### Logging Dialog

[![Logging Dialog](resources/images/dialog_output_logging_small.png)](resources/images/dialog_output_logging.png)

Although it is possible to export output after a run, this dialog can be used to save it automatically. Check **Enable Logging**, and then choose which of the Normal, Trace, and Stats Output windows to save.

- The files are written when a run has finished, not while it is running. If EPICpy is closed or crashes during a run, nothing is saved for that run.
- They are saved in a folder called **logging**, next to the device file, as `normal_output.txt`, `trace_output.txt`, and `stats_output.html`.
- **Write Mode** determines whether each run replaces the earlier files (**Overwrite**) or is added to the end of them (**Append**).

### Device Options Dialog

[![Device Options Dialog](resources/images/dialog_device_options_small.png)](resources/images/dialog_device_options.png)

This dialog will present 0 or more checkboxes that allow toggling features of the current task device without altering the corresponding code. Note that exposing options for this menu is optional and some devices may not expose any.

### Sound Text Settings Dialog

[![Sound Text Settings Dialog](resources/images/sound_text_settings_small.png)](resources/images/sound_text_settings.png)

Sound and Speech objects displayed on the Auditory Views can be adorned with several pieces of information. Note that sounds always show the Timbre and Speech always show the Content.

### Font Settings Dialog

[![Font Settings Dialog](resources/images/font_settings_small.png)](resources/images/font_settings.png)

Although the font used by EPICpy is set, this dialog allows you to set the font size used.

### Light and Dark Mode

EPICpy follows the light or dark setting of your operating system. There is no separate setting in EPICpy.

## Editing Rule Files

Right-click the Normal Output, Info Output, or Trace Output window and choose **Edit Production Rule File** to open the current rule file in a text editor. EPICpy uses the application your operating system has set as the default for `.prs` files, so to use a different editor, change that default. See [Text Editors for EPIC Modeling](text_editor_for_epic_modeling.md) for recommended editors.

The same right-click menu can open the Normal Output text, the device's data file, and the device folder.

## Running/Managing Simulations

Once you have your device and rules loaded (an perhaps an encoder or 2), you are ready to run a simulation. The **Run->Run_Settings** menu allows you to view and alter the parameters for running your simulation:

[![Run Settings Dialog](resources/images/dialog_run_settings_small.png)](resources/images/dialog_run_settings.png)

In most instances, you will want to enable the **Run Command Duration** `Run Until Done`, with a **Real Time Per Step** of `0 msec(s)`. To watch the model as it runs, set **Display Refresh** to `After Every 1 step(s)`. To finish as quickly as possible, press **[Run continuously at maximum rate without display or text refresh]**, which sets it to `None During Run`. If you are starting a new run (updated device, ruleset, etc.), you may want to clear out the data using the **[Delete Datafile]** button. This isn't needed if **Run&#10145;Overwrite_Previous_Data** is checked. Press [**OK**], and you are ready to choose the **Run&#10145;Run** menu option to start your simulation. The lists below explain the other options available on the Run Settings dialog. For running several parameter strings or rule files at once, see [Running Simulations](running_simulations.md).

**Run Command Duration**

Run Command Duration allows you to specify the stopping rule for the simulation:

- **Run For**: Specifies a number of simulated milliseconds or a steps to run. You can specify this value in steps (third row from the top) or in milliseconds (first row). Steps are 50 ms in duration, running for 50 ms is equivalent to running 1 step. No matter where you are in the simulation (other than the end), this will run for X more ms. Think of this as asking EPIC to run for a specified simulated time period.
- **Run Until**: Specifies a simulated timestep within the simulation -- when this point has been reached, the simulation halts. If you press Run->Run while already at or past this point, nothing will be done. Think of this as asking EPIC to run until a particular simulated temporal milestone.

**Display Refresh**

As the simulation runs, EPIC will draw any visual or auditory information being represented on the device and in the sensory and perceptual systems on the Physical, Sensory, and Perceptual View windows, respectively. Although updates to these windows are being done quickly, these drawing routines and the information exchange that fuel them can slow down the simulation. In general, when developing a model, it is common to enable display refresh so that you can visually monitor the view windows as the simulation progresses. However, when producing large simulated runs, it will be much faster to disable this graphical output. Here are the options:

- **After Every X Steps**: With X set to 1, this is essentially the normal mode of operation whereby the contents of the device display and EPIC's visual and perceptual processors are depicted in the view windows dynamically as the simulation progresses. This mode is slower than choosing **None During Run**. Larger values of X update the view windows less often, which is faster.
- **After Every X Secs**: Updates the view windows at a time interval instead of after a number of steps.
- **None During Run**: In this mode, view window updates are completely disabled. When the simulation ends, you _may_ see something drawn on the view windows, but only if there were objects represented in the corresponding processors when the simulation ended.

**Text Refresh**

As the simulation runs, EPIC will produce a decent amount of text -- primarily consisting of a dump of EPIC's Working Memory (WM) after each 50 ms step. Because printing this text slows down the simulation, it is currently always shown *after* the run, and the other options on the dialog are disabled:

- **None During Run**: EPICpy will cache printed text and only print it to the Normal Output and Trace windows *after* the entire simulation run has finished. Note that simulations that generate a lot of text (either long runs, and/or runs with a great deal of WM content) may take a few moments to render all the cached text after the simulation finishes.

## Windows Menu

[![Windows Menu](resources/images/menu_windows_small.png)](resources/images/menu_windows.png)

- **Clear Output Windows**: Clears the Info, Normal, Trace, and Stats Output windows.
- **Restore ...**: Shows a window again after it was closed.
- **Restore Default Layout**: Shows all windows in their original position. See [Window Positioning](epicinterface_windows.md#window-positioning).

## SimTools Menu

These tools show different views of a finished run. See [SimTools](simtools.md).

## Help Menu

[![Help Menu](resources/images/menu_help_small.png)](resources/images/menu_help.png)

- **About**: Shows information about EPICpy.
- **Help**: Opens this documentation in your web browser.
- **Tests**: Checks whether EPICpy works properly on your computer. See [Checking Your Installation](running_simulations.md#checking-your-installation).
