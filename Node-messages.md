![alt text](https://github.com/maybites/blender.NodeOSC/blob/master/help/assets/NodeMessage_Stop.png)

* **execute:** indicates when the node trees should be updated:
  * _on each message:_ updates whenever a new message arrives
  * _on specific message:_ updates only once the specified message arrives
* **message:** specific message that triggers tree update
* `VERY IMPORTANT: read the exclamation info`

On server startup:

![alt text](https://github.com/maybites/blender.NodeOSC/blob/master/help/assets/NodeMessage_Run.png)

This list is generated when the server is started. It shows all OSC handlers that are created by nodes. No value can be edited, this needs to be done directly on the node.