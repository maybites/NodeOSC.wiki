It is possible to execute custom functions:

<img width="500" alt="custom_function_calls" src="https://user-images.githubusercontent.com/148945/201087218-4ea51517-2c8a-4e9f-bf21-6748f7343d73.png">

where:

datapath: `bpy.data.texts['my_script'].as_module().my_function('{0}',{1})`

format: `address, args`


is referencing the text object called 'my_script' with the function called 'my_function', passing on the address and the arguments array:

<img width="606" alt="custom_script" src="https://user-images.githubusercontent.com/148945/201088260-349a5379-983c-49c7-a646-a0a897753a64.png">

```
'''
functions used by message handlers
'''
import bpy
def my_function(address, args):
    
    print("my_function received :",address, args)
```