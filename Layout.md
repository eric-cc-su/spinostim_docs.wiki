## Default GUI Screen

Shown below is the default screen when first opening the GUI. This same screen also be the one that will be restored after a reset. At this point there are no active settings or buttons and all values are set to their default values.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/defaultScreen.jpg)


## GUI In Use

The image below shows the GUI in use. Each group of buttons or settings are in a colored box which is shown by the [legend](Layout#legend). 

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/allActive.jpg)

- [**Group Buttons:**](Topic-Page#groups) These are the buttons that determine what groups are considered enabled(white), disabled(white but not clickable) or active(green). One group corresponds to one pulse configuration that is going to be sent out from the GUI. There can be up to eight groups active/configured for one session.

- [**Electrode Buttons:**](Topic-Page#electrodes) These buttons control what state the electrode is going to be in for the stimulation process. The electrodes have a default state of disabled(white) with the possibility to be configured as ground(black), or stimulator(red) electrodes. Electrodes states are stored per each of the groups.

- [**Global settings:**](Topic-Page#global-settings) These settings are set once and are applied to every group.

- [**Pulse Settings:**](Topic-Page#pulse-settings) These settings control the different variables needed in creating a pulse to be sent. Each group has its own respective pulse settings.

- [**Reset Button:**](Topic-Page#reset) This button resets everything to their default values, and disables all buttons.

- [**Stop Button:**](Topic-Page#stop) This button will kill the process immediately and return to the state prior to clicking the run button.

- [**Run Button:**](Topic-Page#run) This button sends all of the enabled groups and their respective settings to generate pulses and set the electrodes. Error checking is run here before any values are actually sent from the GUI.

- [**Error Checking Button:**](Topic-Page#error-checking) This button applies error checking to all of the groups to ensure there are no invalid settings being sent.

- [**Balance Charges Button:**](Topic-Page#charge-balancing) This button applies the charge balancing algorithm regardless of whether charge balancing is enforced (Pulse Settings option) or not. This will ensure .1% precision of (negative pulse width * negative amplitude)/(positive pulse width * positive amplitude) by rounding either positive pulse width and amplitude or negative pulse width and amplitude.


## Legend 
![](https://github.com/eric-cc-su/spinostim_docs/blob/master/legendForAllActive.jpg)
