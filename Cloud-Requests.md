```
 __ __ __     __ __ __   __ __ __    __ _     __ __ __   __ __ __   __   __
/  __ __/    /   _ __/  /  __ __/   /    \   /__   __/  /   _ __/  / /__/ /     
\__ __  \   /   /__ _  /   __  \   /  /\  \    /  /    /   /__ _  /  __  /    
/__ __ _/  /__ __ __/ /__ /  \__\ /_ /  \_ \  /__/    /__ __ __/ /_/  /_/

         __ __ __     __   __    __ _     __  __      __ __ __
        /  __ __/    /  \ /  /  /    \   |  |/ /    /   __ __/
        \__ __  \   /  / \  /  /  /\  \  |     \   /   __ __/
        /__ __ _/  /__/ \__/  /__/  \__\ |__|\__\ /__ __ __/
```

Scratch Snake has a built-in request handler. Download the scratch request sprite: https://github.com/Zocker-Welt/ScratchSnake/blob/main/assets/Requests.sprite3

# Cloud requests tutorial
**How to use it**
```python
from cloud import Cloud
import encoder

API_keys = {
    "name" : "username",
    "key" : "session_id",
    "id" : "project_id"
}

cloud = Cloud()
cloud.newObject(API_keys["name"], API_keys["key"], API_keys["id"])

"""
This is the place where you make your function
each fucntion gets some arguments and then returns a value
"""

def ping(arg1):
    return arg1

def sum(arg1, arg2):
    return int(arg1) + int(arg2)

last_request = "None"

while True:
    request = cloud.get_var("REQUEST")
    if request != last_request and request != None:
        last_request = request

        request = encoder.decode(request)
        request_parts = request.split("@")
        id = request_parts[0]
        name = request_parts[1]
        args = list(request_parts[2:])
        
        # These ifs are calling the functions
        if name == "ping":
            response = f"{id}@{ping(args[0])}" # You have a list of args, where you call your function ad the args that you need
        elif name == "sum":
            response = f"{id}@{sum(args[0], args[1])}"
        
        cloud.set_var("RESPONSE", encoder.encode(str(response)))

```


Now go to your scratch project


![](https://github.com/Zocker-Welt/ScratchSnake/blob/main/wiki/block_12_2_2024-7_16_55%20PM.png)


When the block is running it sends a **ping** request. The data returned by the function is returned to the project.


![](https://github.com/Zocker-Welt/ScratchSnake/blob/main/wiki/screenshot_cloud_request.png)

# Examples
**Script that loads your message count**

![](https://github.com/Zocker-Welt/ScratchSnake/blob/main/wiki/cloud_requests_example1.png)
```python
from cloud import Cloud
import encoder

API_keys = {
    "name" : "username",
    "key" : "session_id",
    "id" : "project_id"
}

cloud = Cloud()
cloud.newObject(API_keys["name"], API_keys["key"], API_keys["id"])

def sum(arg1, arg2):
    return int(arg1) + int(arg2)

last_request = "None"

while True:
    request = cloud.get_var("REQUEST")
    if request != last_request and request != None:
        last_request = request

        request = encoder.decode(request)
        request_parts = request.split("@")
        id = request_parts[0]
        name = request_parts[1]
        args = list(request_parts[2:])
        
        if name == "sum":
            response = f"{id}@{sum(args[0], args[1])}"
        
        cloud.set_var("RESPONSE", encoder.encode(str(response)))

```
# Features
**1.** Free request name

**2.** Short code -> faster

**3.** Can send a lot of arguments