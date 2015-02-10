`ibl_stuff` API gets initialized differently depending on the environment, this way we are able to keep compatibility across different host softwares.

## How does it work?

Everytime you import ibl_stuff API [`init_host()`](https://github.com/csaez/ibl_stuff/wiki/API-Documentation#apiinit_hosthostnone) is called.

`init_host` tries to find one of the host modules (`maya` or `nuke` at the moment). If the module is found, it means that the code is running within the host and all API calls go to its respective module, otherwise it tries the next host.

If there's no host, it fallback to standalone mode (called `base`).

## Where is this implemented?

It's implemented in [`ibl_stuff/api.py`](https://github.com/csaez/ibl_stuff/blob/master/ibl_stuff/api.py) (don't be shy, take a look at the code!).

The current host availables and the pointers to its modules are stored in a dictionary called `HOST_MODULES` defined in the header of the file.

## How to add support for a new host?

Lets say we want to add support for [Blender](http://www.blender.org) as a case study. Where to start?

#### 1. Adding an entry point.

To add an entry point we should add Blender to `HOST_MODULES`, located in [`ibl_stuff/api.py`](https://github.com/csaez/ibl_stuff/blob/master/ibl_stuff/api.py), like so:

```python
HOST_MODULES = {
    "maya": "ibl_stuff.libs.maya",
    "nuke": "ibl_stuff.libs.nuke",
    "base": "ibl_stuff.libs.base",
    "bpy": "ibl_stuff.libs.blender",  # blender's entry point!
}
```

> `bpy` is the name of Blender's module (from **b**lender **py**thon, I guess).

#### 2. Adding blender's module

We should now create the module for blender, located at `ibl_stuff/libs/blender.py` (or whatever we have specified as an entry point).

```bash
$ touch ibl_stuff/libs/blender.py
```

#### 3. Using `base` implementation as a starting point.

Nice, our new empty module gets called each time we import `ibl_stuff.api` within Blender... problem is: it's empty!

In order to take advantage of the base implementation we should edit the blender's module (ibl_stuff/libs/blender.py) importing `base` into the current namespace, like so:

```python
from ibl_stuff.libs.base import *


# add your implementation here...
```

#### 4. Overriding

Now it's time to override some API functions so they behave differently when called within Blender, let's try overriding [load_ibl](https://github.com/csaez/ibl_stuff/wiki/API-Documentation#apiload_ibltitle).

```python
from ibl_stuff.libs.base import *


def load_ibl(title):
    print "Hello from Blender!"

```

#### 5. Extending instead of overriding!?

Sometimes is preferable to add instead of replace the current behaviour. You can easily archieve this by storing a reference to the `base` implementation before override it with your own definition, like so:

```python
from ibl_stuff.libs.base import *


__base__load_ibl = load_ibl
def load_ibl(title):
    result = __base__load_ibl(title)
    print "Hello from Blender!"
    return result
```


#### 6. Let's try it out!

```bash
>>> from ibl_stuff import api
>>>
>>> api.load_ibl("foo")
False
>>>
>>> api.init_host("bpy")
>>> api.load_ibl("foo")
Hello from Blender!
False
```

> This example is intended to be executed from a standalone python console, if you try this within Blender it should be initialized as `bpy` automagically.
