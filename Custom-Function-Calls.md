There are now two ways to execute custom functions like this one:

<img width="606" alt="custom_script" src="https://user-images.githubusercontent.com/148945/201088260-349a5379-983c-49c7-a646-a0a897753a64.png">

```
'''
functions used by message handlers
'''
import bpy
def my_function(address, args):
    
    print("my_function received :",address, args)
```

# The easy and fast way

This is the recommended way, because the script is parsed only once and thus the execution is very efficient.

<img width="385" alt="customScriptCall" src="https://user-images.githubusercontent.com/148945/202925988-e90a737d-d77b-4e5f-9b77-a90579459111.png">

where:

datapath: `script(my_script).my_function`

format: `address, args`

is referencing the text object called 'my_script' with the function called 'my_function', passing on the address and the arguments array.

# The flexible way

This is the legacy way and should only be used if the above solution doesn't get you to the desired result.

<img width="500" alt="custom_function_calls" src="https://user-images.githubusercontent.com/148945/201087218-4ea51517-2c8a-4e9f-bf21-6748f7343d73.png">

where:

datapath: `bpy.data.texts['my_script'].as_module().my_function('{0}',{1})`

format: `address, args`


is referencing the text object called 'my_script' with the function called 'my_function', passing on the address and the arguments array.

# Limitations

* You need to enable Format and pass on a variable to the custom function.
* You cannot use Loop.
* You cannot send messages this way.
