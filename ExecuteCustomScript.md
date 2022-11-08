
![screenshot](https://user-images.githubusercontent.com/3625655/200114083-e2a82374-27f3-4008-9ec7-ed9cc3d5a74a.png)

this datapath and format:

datapath: `exec("f=bpy.data.texts['my_script'].as_module()\nf.my_function('{0}','{1}')")`

format: `address, args`


is referencing the text object called 'my_script' with the function called 'my_function', passing on the address and the arguments array:


```
'''
functions used by message handlers
'''
import bpy
def my_function(address, args):
    
    print("my_function received :",address, args)
```
