This section highlights the GUI when it is in its default state and when it is ready to a communicate a pulse profile state.

## Default GUI Screen

Shown below is the default screen when the GUI is first opened or when all groups have been reset. At this point, there are no active settings or buttons and all values are set to their default values.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/defaultScreen.jpg)


## GUI In Use

The image below shows the GUI in use. Button or settings groups are marked by colored boxes, indicated by the [legend](#legend). 

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/allActive.jpg)

## Legend 
![](https://github.com/eric-cc-su/spinostim_docs/blob/master/legendForAllActive.jpg)

- [**Global settings:**](Functions-and-Reference#global-settings) These settings are set once and are applied to every group.

- [**Pulse Settings:**](Functions-and-Reference#pulse-settings) These settings control the different variables needed to create a pulse profile. Each group has its own set of pulse settings and these settings need to be set individually for each group.

- [**Group Buttons:**](Functions-and-Reference#groups) These are the buttons that determine what groups are considered enabled (white), disabled (white but not clickable) or active (green). Each group represents a pulse profile that will be configured on the paddle. There can be up to eight groups active/configured for one session.

- [**Reset Button:**](Functions-and-Reference#reset) If no group is active (green), then this button resets everything to their default values, deactivates all groups, and disables all buttons. However, if a group is active and the corresponding group button is green, pressing the reset button will only reset settings for that particular group.

- [**Electrode Buttons:**](Functions-and-Reference#electrodes) These buttons control what state each electrode will be in for the stimulation process. The electrodes have a default state of disabled (white) with the possibility to be configured as ground (black), or stimulator (red) electrodes. Clicking an electrode button repeatedly will cycle through these states and electrode states are stored separately for each group. For safety and implementation reasons, some electrodes may not be available in certain configurations and clicking an electrode button may not cycle through all three states. This may change as different electrodes are selected.

- [**Error Checking Button:**](Functions-and-Reference#error-checking) This button applies error checking immediately to all of the active groups to ensure that all groups are configured correctly. Errors will be presented in a popup message window, otherwise, a message indicating that there are no errors will be shown.

- [**Balance Charges Button:**](Functions-and-Reference#charge-balancing) This button applies the charge balancing algorithm immediately, regardless of whether or not the user has selected "enable charge balancing" in the group's pulse settings. This ensures .1% precision for `(negative pulse width * negative amplitude)/(positive pulse width * positive amplitude)` by rounding either positive pulse width and amplitude or negative pulse width and amplitude.

- [**Stop Button:**](Functions-and-Reference#stop) This button will end the execution process when the continuous number of cycles feature is selected (via checkbox in global settings). No settings or groups are deleted or reset. 

- [**Run Button:**](Functions-and-Reference#run) This button runs error checking on all active groups, configures the paddle with all of the active groups' settings and begins stimulation on the paddle. 
