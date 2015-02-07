## ibl_stuff.api

`ibl_stuff` provides a _fully tested_ API to manage lightrigs (a.k.a. ibls).

We are actually exposing the same API used by the builtin graphical user interface... there are no blackboxes here.

To get access to the API you should simply import it like so:

```python
from ibl_stuff import api
```

---

### api.`get_library()`

Returns the directory of the current library (`str`).

> The library is the folder where ibls are stored.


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

It saves the changes on ibl to a file in order to make them persistent.

If ibl is in memory only or the operation fails for whatever reason it returns `False`, otherwise it returns `True`.


### api.`clear_cache()`

All calls to the API are cached in order to speed up things, this function simply clear the cache in case of corrupt data or to ensure your calls are going through the filesystem.