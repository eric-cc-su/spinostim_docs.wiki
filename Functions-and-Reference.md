This page gives in-depth explanations and examples of each button/setting highlighted in the layout page.

## Electrodes
Each electrode has a label with a letter value from A-H and number value from 1-6 (e.g. A1, C5). We will reference electrodes by their labels for the rest of the documentation.

When a group is activated, the electrodes are all disabled by default (see below).

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/defaultElectrodes.JPG)

Selecting an active group will allow electrode states to be changed. Clicking an electrode button will cycle through the electrode's possible states as a stimulator (red), ground (black), or inactive (white). Electrodes B5 and B6 below have been selected as stimulators and electrode A5 has been selected as a ground.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/electrodesSet.JPG)

It is important to note that every electrode can be a stimulator, but not every electrode can be a ground electrode. Setting an electrode as a stimulator prevent certain other electrodes from functioning as stimulators as well. This is a built-in function, and invalid configurations are not permitted. In some cases, electrodes cannot be activated at all.

## Groups
Every group consists of pulse settings and electrode configurations that apply solely to that group. When the GUI is first started, or when everything has been reset, all groups are disabled as shown below.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/disabledGroupButtons.jpg)

There is a checkbox below each of the group buttons which will allow it to be enabled and thus clickable (shown below).

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/oneEnabledGroupButton.JPG)

When the checkbox corresponding to a group is clicked and the group is enabled that means that group's configurations will be sent when the run button is pressed. To edit a group, the group button for that group must be clicked. When that button is clicked it will turn green (see Group #1 below) signifying that the group is active. 

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/groupButtonG1Active.JPG)

Only one group can be active at a time, which means that only one group can be edited at any given time. When more than one group is enabled, the active group can be changed among only those enabled groups. The display of the pulse settings and electrode configurations will be updated according to the groups that is active. In the image below, Group 1 is active and Groups 2 and 4 are enabled, indicating all three group configurations will be sent out when the run button is clicked.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/groupButtonG1ActiveMultipleEnabled.jpg)

Please note that a group will retain its settings even if it is disabled by clicking the corresponding checkbox for that group.

## Settings

### Pulse Settings
The pulse settings apply to each individual group and must be set separately from group to group. 
- **Pulse Width**: This sets the duration of the pulse in milliseconds. There are separate fields for the positive and negative duration.
- **Amplitude**: This sets the amplitude of the pulse in milliamperes. There are separate fields for the positive and negative amplitudes. The acceptable range of amplitude values is from 0.04 to 10.20mA. Values will automatically be rounded down to the nearest multiple of 0.04mA. Please note that this means 0.03mA will be rounded to 0.00mA, not 0.04mA.
- **Number of Periods**: This sets the number of periods executed in one cycle. This value can be set within the range of 1 to 65535, inclusive.
- **Polarity**: This sets the second pulse’s polarity in the period with options for positive and negative.
- **Period**: This sets the time interval between the positive peaks of each pulse. The pulse interval cannot exceed a value of 65535 microseconds and must be greater than, or equal to, the sum of the interpulse interval, positive pulse width, and negative pulse width. The difference between the period and the sum of the aforementioned values will be a delay between consecutive pulses in the same group.
- **Interpulse Interval**: This sets the time interval between the falling edge of the positive peak and the falling edge of the negative peak in the same pulse in the case of positive polarity. Here, we use falling edge to describe the edge that decreases in value from 0 to a negative value. For negative polarity, this is the delay between the rising edge of the negative peak and the rising edge of the positive peak.
- **Group Delay**: This sets the time delay between the execution of each group.
- **Enforce Charge Balancing**: When selected, this enforces charge balancing before the group is executed.

### Global Settings
The global settings apply to all groups and only need to be set once.
- **Number of Cycles:** One cycle is when all active groups are executed. This sets the number of cycles that are executed at run time. There is also a continuous option for the number of cycles which will allow the groups to be cycled through until the stop button is pressed. Please note that when the continuous button is pressed the number of cycles spinbox will be disabled.

## Error Checking
In order to ensure that user-defined settings will not cause problems, there are checks in place to notify the user and stop the execution of a misconfigured group. Error checks include making sure values do not exceed maximum or minimum values, or that requirements are meant for configuring and running electrode groups. These checks will be triggered when the run button is clicked or when the start error checking button is pressed. In the case of the start error checking button only the group that is active will have error checking applied to it.

Some important things to note:
- Settings are limited to a maximum amplitude of 10.20 milliamperes
- Amplitudes and pulse widths cannot be 0.
- The period needs to be greater than or equal to the sum of the pulse width values and the interpulse interval.
- All timing settings are limited to a maximum value of 65535 microseconds. Due to the check previously listed only period can ever be equal to the maximum time. 
- Electrode groups require at least 1 ground electrode and between 1 to 4 stimulating electrodes to run.

## Run
The "Run" button will perform a check to ensure the FTDI cable is detected, and then the standard error checking. When no errors are detected, the global settings and the enabled groups (with their respective pulse settings and electrode configurations) will be executed. Any detected errors will result in a popup dialogue, preventing execution. In the case of no FTDI cable being detected, there will be a pop up box with options to "retry" (default option) or "cancel" as seen below. 

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/runWithNoFTDI.JPG)

The "retry" option will again attempt to detect an FTDI cable, and when it does it will continue to run as expected. Before selecting the "retry" option turn off the PCB, plug in the FTDI cable, power the PCB back on and hit retry. The "cancel" option will return the user back to the main window. Note that the "cancel" option should be used in the case of a plugged in cable not being detected.

## Stop
The "Stop Continuous" button will end any running stimulation that is using the "continuous" cycles feature and return the GUI to the previous point before the "Run" button was pressed. 

Please note that the "Stop Continuous" button will only become enabled when the continuous number of cycles box is checked, and the run button is clicked.

## Reset
The "Reset" button functionality is closely tied into the [group buttons](#groups). The reset button will reset all pulse settings, global settings, and electrode configurations. When there is an active group when the reset button is clicked, the settings for that active group will be reset. However, if there are no active groups and the reset button is clicked the user will be asked if they want to reset all groups and must click yes or no in order to continue (shown below). 

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/promptForReset.JPG)

This functionality allows a user to either choose the group they want to reset or start over and reset all of the groups.

## Charge Balancing
It may be necessary to ensure that the pulse widths and amplitudes are properly balanced. The GUI provides options to enforce and run charge balancing at will or at run time to make sure a group is properly configured. Charge balancing ensures .1% precision for `(negative pulse width * negative amplitude)/(positive pulse width * positive amplitude)` by rounding either positive pulse width and amplitude or negative pulse width and amplitude.

The "Balance Charges Now" button will immediately balance charges for the active group when clicked. If you want to wait until run time to balance charges, the "Enforce Charge Balancing" checkbox for each group will make sure that charges are balanced for the selected groups when the pulse settings are run.