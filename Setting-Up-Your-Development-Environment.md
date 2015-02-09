## Installing ibl_stuff
1. Fork and clone [the repo][repo].
2. Create and activate a [virtual environment through `virtualenv`][virtualenv].
3. Install `ibl_stuff` and its dependencies by typing in your terminal: `python setup.py develop`.
4. Start developing.

## Testing
Once installed check if the testsuite runs properly, to do so type the following in the terminal:
```bash
$ nosetests --with-coverage --cover-package ibl_stuff
```
## Running
You can run `ibl_stuff` as standalone or within a host software that supports Qt/PySide.

##### As standalone
`ibl_stuff` GUI relies heavily on `PySide`, so make sure it's available in your `virtualenv` (I usually symlink the modules from the Maya install) and type the following in a terminal:

```bash
$ python ibl_stuff/__init__.py
```

##### Within a host software (i.e. Maya, Nuke).

Type this in a python console within the host.

```python
import ibl_stuff
ibl_stuff.show()
```


[repo]: https://github.com/csaez/ibl_stuff.git
[virtualenv]: http://virtualenv.readthedocs.org/en/latest/