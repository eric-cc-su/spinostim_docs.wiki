This wiki has been established to help document the software aspects of the Spinostim Capstone 2016 project on spinal stimulators, sponsored by Micro-Leads of Boston, MA.

### Summary
The GUI is the interface that clients will use to configure the paddle. We have designed the GUI to represent the layout of the electrodes on the paddle, where every electrode has a respective button that can set the electrode as a stimulator or receiver. In addition, the GUI allows the configuration of up to 8 groups, to allow users to configure multiple uses for the paddle. Additional groups are optional and can be activated, de-activated, and edited at will. Each group has configurable settings, including the amplitude, pulse width, pulse duration, etc. These settings are all saved locally when users switch between groups and all groups can be reset to give the user a clean slate. Finally, when a user is ready to use a group, they can choose to implement charge balancing before running the configuration on the paddle.

### J2 Connector Wiring Diagram
Shown below is the wiring diagram for connector J2. This connector is a serial connector to the FTDI cable. The pins are labeled in the picture with Pin #1 being the far right pin and Pin #6 being the far left pin. There is also a [legend](Home#j2-connector-wiring-diagram-legend) below showing which colored wire goes to which pin.
 
![](https://github.com/eric-cc-su/spinostim_docs/blob/master/board.jpg)

### J2 Connector Wiring Diagram Legend
![](https://github.com/eric-cc-su/spinostim_docs/blob/master/legendForWiringDiagram.jpg)