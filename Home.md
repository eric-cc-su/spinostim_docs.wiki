This is the user guide for Spinostim, originally the Spinostim Capstone 2016 project on spinal cord stimulators, sponsored by Micro-Leads Inc. of Boston, MA. The system was constructed by Colleen Finnegan, Michael Hoang, Kenneth Staley Jr, Eric Su, Alexander Teixeira, Liane Wong and advised by John Kimani of Northeastern University, Boston, MA.
### Summary

The GUI is the interface that clients will use to configure the paddle. We have designed the GUI to represent the layout of the electrodes on the paddle, where every electrode has a respective button that can set the electrode as a stimulator or ground. In addition, the GUI allows the configuration of up to 8 groups to allow users to configure multiple uses for the paddle. Additional groups are optional and can be activated, de-activated, and edited at will. Each group has configurable settings, including the amplitude, pulse width, pulse duration, etc. These settings are saved locally, allowing users to switch between groups. Also, all groups can be reset to provide a clean slate for new configurations. Finally, when a user is ready to use a group, they can choose to implement charge balancing before running the configuration on the paddle.

### J2 Connector Wiring Diagram
Shown below is the wiring diagram for connector J2. This connector is a serial connector to the FTDI cable. The pins are labeled in the picture with Pin #1 being the far right pin and Pin #6 being the far left pin. There is also a [legend](#j2-connector-wiring-diagram-legend) below showing which colored wire goes to which pin.
 
![](https://github.com/eric-cc-su/spinostim_docs/blob/master/board.jpg)

### J2 Connector Wiring Diagram Legend
![](https://github.com/eric-cc-su/spinostim_docs/blob/master/legendForWiringDiagram.jpg)