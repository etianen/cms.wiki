# Media app

The media app provides a file and image management interface to the CMS admin. It also integrates with [[Rich text editors]]
to provide a file browser and image browser interface that allows images and files to be uploaded directly into the editor.


## Installing the media app

**Note:** If you create a [[default CMS project|Creating a new etianen-cms project]], then this will be installed for you.

The following steps will install the media app:

1. Install the [[CMS core app]].
2. Install the [[Permalinks]] feature.
3. Add `"cms.apps.media"` to your `INSTALLED_APPS` setting.


## Using the media app in rich text editors

By installing the media app, [[Rich text editors]] will be configured to use it as a file and
image browser implementation when embedding links and images. Look for the small browse button next to the URL field when
embedding links or images.


## Using the media app in your models

To encourage media re-use within your site, it can be useful to avoid using raw `FileField` and `ImageField` properties
on your model, and instead link to files and images stored by the media app. Two custom Django models fields are
provided by the media app for this purpose:

```python
from cms.apps.media.models import ImageRefField, FileRefField

class MyModel(models.Model):

    # A required image.
    image = ImageRefField()
    
    # An optional file.
    file = FileRefField(
        blank = True,
        null = True,
    )
```

CMS admin users will be able to link previously uploaded files and images into `FileRefField` and `ImageRefField`
properties, allowing files and images to be re-used between models. They can also upload new files and images directly into
these fields if there's nothing in the media database that currently matches their needs.