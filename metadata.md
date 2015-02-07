IBLs Metadata is stored as a `JSON` file, the full spec is not fully defined but these are the current fields.

```json
{
    "title": "",
    "type": "",
    "lighting": "",
    "location": "",
    "tags": [],
    "projects": [],
    "author": "",
    "date": "",
    "comments": "",
    "pano": "",
    "sample": ""
}
```

Where:
* `title`: IBL title.
* `type`: IBL type, it could be Look-Dev, Model Checker or whatever make sense for the project.
* `lighting`: Lighting conditionm it could be sunny, cloudy and so on.
* `location`: Geographical location where the IBL was shot.
* `tags`: list of words to help classifying the lightrig.
* `projects`: list of projects the IBL belongs.
* `author`: Name(s) of the author(s)
* `date`: gues what? yep, the date
* `comments`: Any note and/or text describing the IBL.
* `pano`: relative filepath to the panorama thumbnail.
* `sample`: relative filepath to the sample render thumbnail.


### IBL objects

To help managing the metadata there's a `IBL` class in the API, it's not supossed to be manipuled directly but it's good to know of its existence.

```python
from ibl_stuff.api import IBL
```

`IBL` is a subclass of a `dict` so you can access all fileds of metadata as a regular python `dict`.

### Methods

#### `from_data(filepath)`

Classmethod that returns an instance of IBL from a json file.

```python
from ibl_stuff import api

ibl = api.IBL.from_data("path/to/json")
```

#### `import_data(filepath)`

Fills up the instance using the json data.

```python
from ibl_stuff import api

ibl = api.IBL()
ibl.import_data("path/to/json")
```

### `export_data(filepath)`

Serialize the instance to a JSON file.

```python
from ibl_stuff import api

ibl = api.IBL()
ibl.export_data("path/to/json")
```