`ibl_stuff` API gets initialized differently depending on the environment, this way we are able to keep compatibility across different host softwares.

### How does it work?

Everytime you import the api [`init_host()`](https://github.com/csaez/ibl_stuff/wiki/API-Documentation#apiinit_hosthostnone) is called.

`init_host` tries to find one of the host modules (`maya`, `nuke`). If the module is found, it means that we are running the code within the host and all api calls go to the it's respective module, otherwise it tries the next host.

If there's no host, it fallback to standalone mode (called `base`).

### Where is this implemented?

It's implemented in the `ibl_stuff.api` module.

The current host availables and pointers to its modules are stored in a dictionary called `HOST_MODULES` defined in the header of the `ibl_stuff/api.py` (take a look at the code, don't be shy!).

## How to implement a new host?

Lets say we want to add support to Blender as a case study...

Where to start?

### 1. Adding an entry point.

To add an entry point we should add blender to the `HOST_MODULES` dictionary located in `ibl_stuff/api.py`, like so:

```python
HOST_MODULES = {
    "maya": "ibl_stuff.libs.maya",
    "nuke": "ibl_stuff.libs.nuke",
    "base": "ibl_stuff.libs.base",
    "bpy": "ibl_stuff.libs.blender",  # blender's entry point!
}
``` 

### 2. Adding blender's module

Now we should create the module for blender located at `ibl_stuff/libs/blender.py` (or whatever we have specified as an entry point).

```bash
$ touch ibl_stuff/libs/blender.py
```

### 3. Using `base` implementation as a starting point.

Ok, so now our new empty module gets called each time we import `ibl_stuff.api` within blender, but it's empty!

In order to take advantage of the base implementation we should edit the blender's module importing it, like so:

```python
from ibl_stuff.libs.base import *

# add your implementation here...

```

### 4. Override whatever you need.

Now it's time to override api functions so the behave differently when called within blender, let try for example overriding load_ibl.

```python
from ibl_stuff.libs.base import *


def load_ibl(title):
    print "Hello from Blender!"

```

### 5. Let's try it out!

```python
>>> from ibl_stuff import api
>>> api.load_ibl("Sunny Boat")
LOADING Sunny Boat
True
>>> api.init_host("bpy")
>>> api.load_ibl("Sunny Boat")
Hello from Blender!
```

Done!