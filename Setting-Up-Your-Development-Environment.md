## Installing ibl_stuff
1. Fork and clone [the repo][repo] (checkout [github docs](https://help.github.com/articles/fork-a-repo)).
2. Create and activate a [virtual environment][virtualenv].
3. Install `ibl_stuff` by typing in your terminal: `python setup.py develop`.
4. Start developing.

## Testing
Once installed check if the testsuite runs properly, to do so type the following in a terminal (from the root of the project):
```bash
$ nosetests --with-coverage --cover-package ibl_stuff
```
## Running
You can run `ibl_stuff` as standalone or within a host software that supports Qt/PySide.

##### As standalone
`ibl_stuff` GUI relies heavily on `PySide`, so make sure it's available in your `virtualenv` (I usually symlink the modules from the Maya install) and type the following in a terminal (from the root of the project):

```bash
$ python ibl_stuff/__init__.py
```

##### Within a host software (i.e. Maya, Nuke).

If you're using a virtual environment your host software will not be able to reach `ibl_stuff` as it's not installed globally, to fix this make sure to add the path to the inner ibl_stuff directory to your `PYTHONPATH` (e.g. `/home/csaez/dev/ibl_stuff/ibl_stuff`).

Once everything is set type this on the python console.

```python
import ibl_stuff
ibl_stuff.show()
```


[repo]: https://github.com/csaez/ibl_stuff.git
[virtualenv]: http://virtualenv.readthedocs.org/en/latest/