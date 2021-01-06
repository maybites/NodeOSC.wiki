Lets have a look at the most simple application: You want to receive an osc message and apply it to a blender property.

A OSC message may look like this:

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

In the following example the osc message would look something like this:

`/custom/osc/message 4 myTexVvalue 5.63 1`

<img src="./images/OscHandlerSimple.png" width="400">