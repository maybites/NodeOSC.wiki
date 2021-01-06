Shows the list of the custom OSC handlers. An OSC handler defines what should happen if an OSC message arrives.
A normal OSC message may look like this:

`/custom/osc/message 4 myTexVvalue 5.63 1`

with the structure

`address args`

where in the above example the args is a tuple with 4 values

* _address_ = /custom/osc/message
* _arg0_ = 4
* _arg1_ = 'myTextValue'
* _arg2_ = 5.63
* _arg3_ = 1

---

**All changes of the OSC handlers will only be applied once the server has been restarted. (This also is true for nodes..)**

---

<img src="./images/NodeCustomMessages.png" width="400">

* **enable:** enables/disable the use of this handler
* **RT/X:** Direction of message. You can choose between  
  * INPUT: only listening to OSC messages with the specified address
  * OUTPUT: only sending OSC messages with the specified address.
  * BOTH: sending and listening.
* **+:** copies this handler
* **x:** deletes this handler
* **address:** OSC address
* **datapath:** the blender datapath to be executed. This works for custom properties, function calls and indices.
* **arg[idx]:** message argument indices define which arguments should be passed on.
  * `()` all arguments are passed on
  * `(2)` only arg2  is passed on
  * `(0, 1, 2)` arg0, arg1 and arg2 are passed on
  * `(3, 0, 1, 2)` reordering the arguments to `arg3 arg0 arg1 arg2`
* **Create new message handler** does as it says.
* **Default address** Default address when importing handlers fomr Keying sets
* **Export OSC config** Exports the custom OSC handlers for using in another file
* **Import OSC config** Imports OSC handlers for using in this file

**It is possible and permissible to create multiple OSC handlers and nodes with the same OSC address.**
