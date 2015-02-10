## Overview

`ibl_stuff` provides a _fully tested_ API to manage lightrigs (a.k.a. ibls).

We are actually exposing the same API used by the builtin graphical user interface... there are no blackboxes here.

To get access to the API you should simply import it like so:

```python
from ibl_stuff import api
```

---
## api.`init_host(host=None)`

Initializes the API depending on the host provided (`str`), current possibilities are `base`, `maya` and `nuke`.

If host == `None` (default behaviour), it tries to guess the host in base of the environment.

> This function is called for you everytime `ibl_stuff.api` is imported, so there shouldn't be any need to call it explicitly under normal circunstances (but is possible!).

For more info on how to implement different behaviours based on the host checkout [Extending ibl_stuff](https://github.com/csaez/ibl_stuff/wiki/Extending-ibl_stuff)

```bash
>>> from ibl_stuff import api
>>>
>>> api.load_ibl("Sunny Boat")
LOADING Sunny Boat
True
>>>
>>> api.init_host("maya")
>>> api.load_ibl("Sunny Boat")
I'm Maya!
True
>>>
>>> api.init_host("nuke")
>>> api.load_ibl("Sunny Boat")
I'm Nuke
True
```

## API functions:

### api.`get_library()`

Returns the directory of the current library (`str`).


### api.`set_library(library_path)`

Sets the library_path (`str`).

This path is stored internally taking advantage of `QSettings` (part of the Qt framework, exposed to python via PySide) so values are persistent between sessions.

To ease things the library_path can also be setted by an environment variable called `IBL_LIBRARY`.


### api.`get_ibls(project=None)`

Retuns a list of ibls in the provided project (`str`), in case project is not provided or doesn't match it returns a list of _all ibls in the library_.


### api.`get_ibl(title)`

Returns an ibl instance by its title (`str`), if there's no match it returns `None`.


### api.`search_ibl(word, project=None)`

Return a list of ibls sorted by matches of word (`str`) in metadata, the function looks on every field of ibl's metadata (very useful for filtering).

If project (`str`) is provided it searches only in the subset of ibls belonging to this project, otherwise it consider all ibls.


### api.`new_ibl(title)`

Creates and return an empty ibl.


### api.`remove_ibl(title)`

Well, it does just that: it removes the ibl titled as in title (`str`).

> WARNING: this function actually removes the files and assets asociated with the ibl, use with precaution.


### api.`save_ibl(title)`

Saves changes on the ibl titled as in `title` (`str`) in order to make them persistent.


### api.`save(ibl)`

Sames as `.save_ibl` but operating directly on an `IBL` instance.


### api.`load_ibl(title)`

It loads the ibl titled as `title` (`str`).


### api.`load(ibl)`

Sames as `.load_ibl` but operating directly on an `IBL` instance.


### api.`clear_cache()`

All calls to the API are cached in order to speed up things, this function simply clear the cache in case of corrupt data or to ensure your calls are going through the filesystem.

---

## IBL objects

To help managing the metadata there's a `IBL` class, __it's not supossed to be manipuled directly__ but it's good to know of its existence.

`IBL` is a subclass of a standard python `dict`, so you can access all fileds of metadata using regular python methods.

#### `IBL.from_data(filepath)`

__Classmethod__ that returns an instance of IBL from a json file.

```python
ibl = api.IBL.from_data("path/to/json")
```

#### `.import_data(filepath)`

Fills up the instance using the json data.

```python
ibl = api.IBL()
ibl.import_data("path/to/json")
```

#### `.export_data(filepath)`

Serialize the instance to a JSON file.

```python
ibl = api.IBL()
ibl.export_data("path/to/json")
```

#### `.save()`

A convenience function to quickly save changes on IBL to the file it was created from (through `IBL.from_data("path/to/json")`

```python
ibl = api.IBL.from_data("path/to/json")

ibl["tags"].append("example")
ibl.save()
```