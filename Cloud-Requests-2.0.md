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

This is an easier version of cloud requests, it is slower but easy to use. For advanced and faster requests [Cloud Requests 1.0](https://github.com/Zocker-Welt/ScratchSnake/wiki/Cloud-Requests)

# Cloud requests
**import the module**
```python
from cloud_requests import Requests
```
**Connect to cloud**
```python
requests = Requests()
requests.newObject("username", "session_id", "project_id")
```
**Start request handler**
```python
requests.run("your request file") # Request file will be explained after this 
```

# What is a request file?
A request file is a python file which contains all the request functions
```python
def ping(args): # When the request ping is called the return value of the function will be returned to the project
    return args[0]

def sum(args):
    return int(args[0]) + int(args[1])
```

# Example
**Script that loads the sum of 2 numbers**

![](https://github.com/Zocker-Welt/ScratchSnake/blob/main/wiki/cloud_requests_example1.png)

**main.py**
```python
from cloud_requests import Requests

requests = Requests()
requests.newObject("username", "session_id", "project_id")

requests.run("main_requests.py")
```
**main_requests.py**
```python
def sum(args):
    return int(args[0]) + int(args[1])
```

# Features
**1.** Free request name

**2.** Short code

**3.** Can send a lot of arguments

**4.** Begginer friendly