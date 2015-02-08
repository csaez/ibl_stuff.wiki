Testing is important, it's the only way to ensure your new extension don't break things!

`ibl_stuff` relies in [Nose](http://nose.readthedocs.org/en/latest/) as testing framework and includes a fairly complete testsuite.

## Dependencies

- [Nose](https://nose.readthedocs.org/en/latest/)
- [Coverage](http://nedbatchelder.com/code/coverage/)

You can install both dependencies through `pip` as following:

```bash
$ pip install nose coverage
```
> I highly encourage you to use `virtualenv` instead of installing libraries globally.

## Running the test suite

The easiest way is running the `nosetests` command from the root of the project:

```bash
$ nosetests
.................
----------------------------------------------------------------------
Ran 17 tests in 0.100s

OK
```

But there's more! we also encourage to check testing coverage whenever is possible, to do so you should run the following from the root of the project:

```bash
$ nosetests --with-coverage --cover-package ibl_stuff
.................
Name                     Stmts   Miss  Cover   Missing
------------------------------------------------------
ibl_stuff                   22     17    23%   8-22, 25-28
ibl_stuff.api                1      0   100%   
ibl_stuff.libs             133      8    94%   24-25, 51, 65, 70-71, 154, 170
ibl_stuff.libs.ibl          40      0   100%   
ibl_stuff.libs.relpath      22      1    95%   37
------------------------------------------------------
TOTAL                      218     26    88%   
----------------------------------------------------------------------
Ran 17 tests in 0.138s

OK
```

> Code snippets assume a *nix system, there should be small differences on Windows.