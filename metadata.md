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
* `type`: IBL type, it could be Look-Dev, Model Checker or whatever makes sense.
* `lighting`: Lighting conditionm it could be sunny, cloudy and so on.
* `location`: Geographical location where the IBL was shot.
* `tags`: list of words to help classifying the lightrig.
* `projects`: list of projects the IBL belongs.
* `author`: Name(s) of the author(s)
* `date`: guess what? yep, the date
* `comments`: Any note and/or text describing the IBL.
* `pano`: relative filepath to the panorama thumbnail.
* `sample`: relative filepath to the sample render thumbnail.


> To help managing the metadata there's a [`IBL` class in the API](https://github.com/csaez/ibl_stuff/wiki/api#ibl-objects).