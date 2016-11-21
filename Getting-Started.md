# How to use the GUI

This page gives step by step instructions to prepare a pulse profile, add a second pulse profile, error check, charge balance and run the created pulse profiles.

## Preparing a pulse profile
When opening the GUI the screen shown [here](Layout#default-gui-screen) will be the starting point.  
1) Enable and activate a group by clicking the checkbox underneath the group button and clicking the group button itself. Activated groups will have a solid white button to indicate that it is available to view and edit. Clicking on an activated group will change its button to solid green, indicating that you are currently viewing and editing that group.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/groupButtonG1Active.JPG)

2) Configure all global settings. Currently, the only global setting is the number of cycles applied to every group.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/globalSettings.JPG)

3) Determine which electrodes are stimulator electrodes and which are ground electrodes for the pulse profile and set them accordingly. Click an electrode button once to make it a stimulator, and one more time to make it a ground. Clicking an electrode button a third time will reset it to be unused. Stimulators are marked as red and grounds are marked as black. If clicking on an electrode does not allow you to change its usage or skips the stimulator phase, then the electrode cannot be used for safety and implementation reasons.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/electrodes.JPG)

4) Set the pulse settings starting with the positive pulse width all the way to the "enforce charge balancing" checkbox. In this case, enforce charge balancing will be checked meaning that when the run button is clicked the amplitudes and pulse widths will be rounded accordingly based on the polarity of the pulse. (If a user wants to apply charge balancing before running the program then the next step is to click "balances charges now".) Please note "group delay" is 0 because no group has been set other than the single active group.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/pulseSettingsSet.JPG)

5) To ensure that there are no errors in the configuration for the active group click "start error checking". This can return multiple different errors but for this example the "no errors" message box is shown (see below).


![](https://github.com/eric-cc-su/spinostim_docs/blob/master/noErrors.JPG)

6) After verifying that there are no errors with the pulse profile there are two options: click run to send the active group or follow steps 1-5 for another group (to enable another group to be sent for stimulation). Hitting the run button will also rerun error checking and enforce charge balancing (due to checkbox being checked in this example). Adding another group will allow a new pulse profile to be created. The image below shows what a final pulse profile looks like for one group.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/settingsApplied.JPG)

