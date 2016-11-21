This page gives more in depth explanations and examples of each button/setting highlighted in the layout page.

## Electrodes
Each electrode has a certain letter and number corresponding to it from A-H and 1-6. From this point forward if specific electrodes will be referenced by their label (ex. A1 or C5).

When the GUI is first started and a group is activated the electrodes are in their default state: disabled (see below).

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/defaultElectrodes.JPG)

Once there is an active group the electrode can be clicked on, which will change their state (and they will display a certain color corresponding to that state). When an electrode is going to be a stimulator it is depicted in the GUI by the electrode turning red, whereas if an electrode is going to be a ground electrode it will be turn black in the GUI. This is shown below where electrodes B5 and B6 are stimulators and A5 is a ground electrode.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/electrodesSet.JPG)

Another important thing to keep in mind is that every electrode can be a stimulator, but not every electrode can be a ground electrode. When an electrode is set to be a stimulator there are corresponding electrodes that will only have the ability to be set as a stimulator or ground electrode but not both. In some cases there will be electrodes that will not even be able to be set at all. 

## Groups
Every group consists of pulse settings, and electrode configurations that apply to just that group. The group buttons shown in the picture below begin all disabled. 

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/disabledGroupButtons.jpg)

There is a checkbox below each of the group buttons which will allow it to be enabled and thus clickable (shown below).

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/oneEnabledGroupButton.JPG)

When the checkbox corresponding to a group is clicked and the group is enabled that means that group's configurations will be sent when the run button is pressed. To edit a group, the group button for that group must be clicked. When that button is clicked it will turn green (see Group #1 below) signifying that the group is active. 

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/groupButtonG1Active.JPG)

Only one group can be active at a time meaning that only one group can be edited at any given time. When more than one group is enabled, the active group can be changed among only those enabled groups and the display of the pulse settings and electrode configurations will be updated according to the group that is active. In the image below Group #1 is active and Group #2 and Group #4 are enabled meaning all three of the group configurations will be sent out when the run button is clicked.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/groupButtonG1ActiveMultipleEnabled.jpg)

Please note that a group will retain its settings even if it is disabled by clicking the corresponding checkbox for that group.

## Settings

### Pulse Settings
The pulse settings apply to each individual group and must be set separately from group to group. 
- **Pulse Width**: This sets the duration of the pulse in milliseconds. There are separate fields for the positive and negative duration.
- **Amplitude**: This sets the amplitude of the pulse in milliamps. There are separate fields for the positive and negative amplitudes.
- **Number of Pulses**: This sets the number of pulses executed in one cycle. The range of values that this can be set to is 1 to 255.
- **Polarity**: This sets the polarity of the paddle with options for positive and negative.
- **Pulse Interval**: This sets the time interval between the positive peaks of each pulse. The pulse interval cannot exceed a value of 6553.5 and must be greater than or equal the sum of intrapulse interval, and the positive and negative pulse width.
- **Intrapulse Interval**: This sets the time interval between the positive and negative peaks within one pulse.
- **Group Delay**: This sets the time delay between the execution of each group.
- **Enforce Charge Balancing**: When selected, this enforces charge balancing before the group is executed.

### Global Settings
The global settings apply to all groups and only need to be set once.
- **Number of Cycles:** One cycle is when all active groups are executed. This sets the number of cycles that are executed at run time.

## Error Checking
In order to ensure that user-defined settings will not cause issues, there are checks in place to notify the user and stop the execution of a misconfigured group. Error checks include making sure values do not exceed maximum or minimum values, or that requirements are meant for configuring and running electrode groups. These checks will be triggered when the run button is clicked or when the start error checking button is pressed. In the case of the start error checking button only the group that is active will have error checking applied to it.

Some important things to note:
- Settings are limited to a maximum amplitude of 10.20 milliamps
- Settings are limited to a maximum time of 6553.5 milliseconds
- Electrode groups require at least 1 ground electrode and between 1 to 4 stimulating electrodes to run.
- The pulse interval minimum needs to be the sum of the pulse width values and the intrapulse interval.

## Run
The "Run" button will perform error checking and execute the active groups with the global settings, pulse settings, and electrode configurations. Any detected errors will result in a popup dialogue, preventing execution. 

## Stop
The "Stop" button will kill any running stimulation and return the GUI to the previous point before the "Run" button was pressed. Before stopping the process, there will be a prompt to ask if the user really wants to stop the running process. If yes then the process will be terminated but otherwise it will continue to run as expected.

## Reset
The "Reset" button functionality is closely tied into the [group buttons](#groups). The reset button will reset all pulse settings, global settings and electrode configurations. When there is an active group when the reset button is clicked the settings for that active group will be reset. However, if there are no active groups and the reset button is clicked the user will be asked if they want to reset all group and must click yes or no in order to continue (shown below). 

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/promptForReset.JPG)

This functionality allows a user to either choose the group they want to reset or just start fresh and reset all of the groups.

## Charge Balancing
