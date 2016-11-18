## Default GUI Screen

Shown below is the default screen when first opening the GUI. This same screen also be the one that will be restored after a reset. At this point there are no active settings or buttons and all values are set to their default values.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/defaultScreen.jpg)


## GUI In Use

The image below shows the GUI in use. Each group of buttons or settings are in a colored box which is shown by the [legend](Layout#legend). 

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/allActive.jpg)

- **Group Buttons:** These are the buttons that determine what groups are considered enabled(White), disabled(White but not clickable) or active(Green). One group corresponds to one pulse configuration that is going to be sent out from the GUI. There can be up to eight groups active/configured for one session.

- **Electrode Buttons:** These buttons control what state the electrode is going to be in for the stimulation process. The electrodes have a default state of disabled(white) with the possibility to be configured as ground(black), or stimulator(red) electrodes. Electrodes states are stored per each of the groups.

- **Global settings:** These settings are set once and are applied to every group.

- **Pulse Settings:** These settings control the different variables needed in creating a pulse to be sent. Each group has its own respective pulse settings.

- **Reset Button:** This button resets everything to their default values, and disables all buttons.

- **Stop Button:** This button will kill the process immediately and return to the state prior to clicking the run button.

- **Run Button:** This button sends all of the enabled groups and their respective settings to generate pulses and set the electrodes. Error checking is run here before any values are actually sent from the GUI.

- **Error Checking Button:** This button applies error checking to all of the groups to ensure there are no invalid settings being sent.

- **Balance Charges Button:** This button applies the charge balancing algorithm regardless of whether charge balancing is enforced (Pulse Settings option) or not. This will ensure .1% precision of (negative pulse width * negative amplitude)/(positive pulse width * positive amplitude) by rounding either positive pulse width and amplitude or negative pulse width and amplitude.


## Legend 
![](https://github.com/eric-cc-su/spinostim_docs/blob/master/legendForAllActive.jpg)
