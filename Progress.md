## 13th of May
- Created project wiki.
- Obtained SEN54 and 3D printed mounting container from Matt.

## 14th of May
- Began thinking about the topology of the Bluetooth mesh network.

## 15th of May
- Found the Zephyr Bluetooth Mesh driver file that will be used to implement the mesh network.

## 16th of May
- Provisioned two Thingy:52 devices to operate with the Zephyr Bluetooth Mesh driver code.
- Successfully demonstrated a mesh network proof of concept - the ability to turn an LED of a Thingy:52 device on/off despite it being too far away to connect via an ordinary Bluetooth connection.

## 17th of May
- Got sensor data off SEN54 using Particle Argon.

## 18th of May
- Finalised ideas around sensor integration and system design.
- Completed block diagrams for the program logic flow.
- Completed hardware architecture diagram.

## 19th of May
- Finalised milestone components.

## 20th of May
- Decided on final roles for the project.
- Submitted milestone project.

## 21st of May
- Committed code that involves setting up the mesh network.
- Found an issue where we're unable to connect two Thingy:52 devices to the mesh network at once. Unable to provision both.

## 22nd of May
- Used the Segger debugging logs to find out that yesterday's error was a stack overflow issue.
- Increased the BT_TX stack size, but the issue still persists. Will find a fix later.

## 25th of May
- Further increased the BT_TX stack size to significantly more than it was previously. The mesh network now works.

## 26th of May
- Rigorously tested the mesh network by trying many permutations of the spacing of the two Thingy:52 devices. There are distances where the phone can't directly turn on/off one of the Thingy:52s, but with the other device between them, it can.

## 27th of May
- Used the other mesh sample project on Zephyr to provision the devices in code instead of using a phone.

## 28th of May
- Begun creating a custom configuration server to send sensor data.

## 29th of May
- Found some online resources which provide useful background information about mesh networks over Bluetooth.
- Tried to add a sensor server, but didn't seem to work. Will look into it more tomorrow.

## 30th of May
- Finally able to send sensor data over the mesh network from Thingy:52 to dongle.
- The communication is only one-way at the moment, and extremely buggy. Will be polishing this up soon.

## 31st of May
- Both sending and receiving are now working. The dongle sends a request to everyone, and they all send their sensor values back.
- Began work on the poster.

## 1st of June
- Data has been loaded into a Python script.
- CLI is now working - i.e. users can request data that they want specifically.
- Mesh is no longer buggy - all messages began coming through after we increased the message queue size.
- Began work on the web dashboard.

## 2nd of June
- Fixed the problem where we need two open serial ports. Now, we type commands into the Python script, and they are put into the PC as CLI input.
- Time synchronisation is now working - i.e. all devices have a universal reference, meaning that even for a large mesh, our timestamps will be accurate.
- Poster is completed.
- Web dashboard is finished, and works well.
- Error checking in the CLI is all done.

## 3rd of June
- Kalman filter is all finished - some signals are now processed for higher accuracy.
- Battery level indicator is finished, demonstrating extra innovation.