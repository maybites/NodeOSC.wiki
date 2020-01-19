### Server settings

![alt text](https://github.com/maybites/blender.NodeOSC/blob/master/help/assets/NodeSettings_Stop.png)

* **Start:** Run the OSC server
* **PyLiblio:** as an alternative to the pure python server there is the pyliblo c-based OSC server. shows better performance on heavy loads. Only available for Windows and OSX (yet).
* **In:** IP address this OSC server is listening on. Only use 127.0.0.1 if your OSC message sender runs on the same machine as blender.
* **Out:** IP address this OSC server is sending the OSC messages to. Only use 127.0.0.1 if your OSC message receiver runs on the same machine as blender.
* **Port:** Port numbers for listening (In) and sending (Out)
* **input rate [ms]:** the frequency the listening server is working through the incoming message queue. 0 = as fast as possible.
* **output rate [ms]:** the frequency the sending server is polling blender properties and sending them as outbound messages.
* **Start at Launch:** starts the server when this blender file is loaded. This works only when you save this blender file while the server is **NOT** running.


![alt text](https://github.com/maybites/blender.NodeOSC/blob/master/help/help/assets/NodeSettings_Run.png)

* **Monitoring and Error reporting:** If errors occur while receiving OSC messages, they will only show (in blender's message bar) if this is toggled on. Use only for debugging, this is a resource intensive functionality.
* **Last OSC message:** Shows not mapped OSC messages. Only the pure python server shows the last OSC message.
