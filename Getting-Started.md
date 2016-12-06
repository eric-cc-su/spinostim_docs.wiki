# How to use the GUI

This page gives step by step instructions to prepare a pulse profile, add a second pulse profile, check for errors, balance charges, and run the created pulse profiles. For questions regarding the buttons and their functionality, please refer to the [**Functions and Reference**](Functions-and-Reference) page.

## Preparing a pulse profile
When opening the GUI, the starting point will be the ["Default GUI Screen"](Layout#default-gui-screen) shown on the Layout page.  

1. Enable and activate a group by clicking the checkbox underneath the group button and then clicking the group button itself. Activated groups will have a solid white button to indicate that it is available to view and edit. Clicking on an activated group will change its button to solid green, indicating that its settings are displayed and the group is available for editing.

    ![](https://github.com/eric-cc-su/spinostim_docs/blob/master/groupButtonG1Active.JPG)

2. Configure all global settings. Currently, the only global setting is the number of cycles applied to every group.

    ![](https://github.com/eric-cc-su/spinostim_docs/blob/master/globalSettings.JPG)

3. Determine which electrodes are stimulator electrodes and which are ground electrodes for the pulse profile and set them accordingly. Click an electrode button once to make it a stimulator, and one more time to make it a ground. Clicking an electrode button a third time will reset it to its unused state. Stimulators are marked as red and grounds are marked as black. If clicking on an electrode does not allow you to change its usage or skips the stimulator phase, then the electrode cannot be used in that role.

    ![](https://github.com/eric-cc-su/spinostim_docs/blob/master/electrodes.JPG)

4. Configure the pulse settings, starting with the positive pulse width and ending with the "Enforce Charge Balancing" checkbox. Please note that when entering any settings, if the enter button is pressed (instead of clicking the next setting to be edited) and the input value is out of range, or there is an error with the value, two error boxes will pop up. In this case, "Enforce Charge Balancing" is checked so the amplitudes and pulse widths are updated accordingly based on the polarity of the pulse when the "Run" button is clicked. In this case, since "Positive Polarity" has been selected, the Negative Duration and Amplitude may be changed. If charge balancing needs to be applied before running the program, then the "Balances Charges Now" button should be clicked. Please note that "Group Delay" is set to 0 because no group has been set other than the single active group. In the case of more than one active group, a Group Delay is probably desirable.

    ![](https://github.com/eric-cc-su/spinostim_docs/blob/master/pulseSettingsSet.JPG)

5. To ensure that there are no errors in the group configuration, click "start error checking". This may return multiple errors, but in this case, the message window indicates "no errors" (see below). If there are multiple errors, then multiple boxes will pop up.

    ![](https://github.com/eric-cc-su/spinostim_docs/blob/master/noErrors.JPG)

6. After verifying that there are no errors with the pulse profile there are two options: click "Run" to execute the active group or follow steps 1-5 to configure more groups for stimulation. Pressing the "Run" button will also perform error checking and enforce charge balancing, if selected, for each new group. Please note that an FTDI cable must be plugged in when clicking the "Run" button. For more details on that please refer to the [Run](Functions-and-Reference#run) subsection of the [Functions and Reference](Functions-and-Reference) page.

    The image below shows what a final pulse profile looks like for one group.

    ![](https://github.com/eric-cc-su/spinostim_docs/blob/master/settingsApplied.JPG)

## Preparing a pulse profile using "continuous" feature

There may be a case where running the pulse profile(s) for an undetermined amount of cycles is ideal. This is covered by the number of cycles "continuous" feature. When preparing a pulse profile using the continuous feature, follow the same steps listed above and during the global seting step, check the "continuous" checkbox as shown below.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/continuous.JPG)

After clicking the run button to begin stimulation, the stop button will be enabled and clickable on the GUI. When the stimulation is at a point where it can be stopped, click the stop button and the stimulation will end. The image below shows the prompt notifying the user that the continuous stimulation has been ended and the state of the system is returned to before the run button was clicked.

![](https://github.com/eric-cc-su/spinostim_docs/blob/master/continuousCycles.jpg)