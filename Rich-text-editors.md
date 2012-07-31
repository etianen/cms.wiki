# Rich text editors

Rich text editors (WYSIWYG editors) are a mainstay of CMS admin systems, and the bane of website developers and
designers alike. etianen-cms comes bundled with the popular [TinyMCE editor](http://www.tinymce.com/), pre-configured to encourage semantic markup
and limit the damage that untrained content editors can wreak on your site.


## Installing the rich text editors

**Note:** If you create a [[default CMS project|Creating a new etianen-cms project]], then this will be installed for you.

The following steps will install the sitemaps framework:

1. Install the [[CMS core app]].


## Using rich text editors with models

You can add rich text fields to your models by using the handy `cms.models.HtmlField`.

```python
from cms.models import HtmlField

class MyModel(models.Model):
    content = HtmlField()
```

This will result in a rich text editor appearing in the CMS admin.


## Using rich text editors with forms

You can add rich text fields to your forms by using the `cms.forms.HtmlWidget` class.

```python
from cms.forms import HtmlWidget

class MyForm(forms.Form):
    content = forms.CharField(
        widget = HtmlWidget,
    )
```


## Configuring rich text editors

The [[default CMS project|Creating a new etianen-cms project]] comes pre-configured with a sensible setup for rich text editors.
You can customize this for your own purposes by editing the `RICHTEXT_SETTINGS` setting in the `settings/production.py` file.

If you're [[Adding etianen-cms to your existing project]], then you can use the [default CMS settings file](https://github.com/etianen/cms/blob/master/src/cms/project_template/project_name/settings/production.py) as a reference for
the recommended rich text settings.

You can replace the default richtext settings on a per-field basis by setting the `richtext_settings` parameter on the `HtmlWidget`.

```python
from cms.forms import HtmlWidget

class MyForm(forms.Form):
    content = forms.CharField(
        widget = HtmlWidget(
            richtext_settings = "custom",
        ),
    )
```

Then, add another entry to the `RICHTEXT_SETTINGS` setting in your settings file, like so:

```python
RICHTEXT_SETTINGS = {
    "default": {
        ...
    },
    "custom": {
        "theme": "basic",
    }
}
```

A full guide to available TinyMCE settings can be found [here](http://www.tinymce.com/wiki.php/Configuration).


## File browser and image browser support

If you have installed the bundled [[Media app]], then the richtext editors will be configured to use this as a file and
image browser implementation when embedding links and images. Look for the small browse button next to the URL field when
embedding links or images.


## Using rich text in your templates.

etianen-cms provides a HTML processor as a Django template filter that helps clean up rich text editor output for
embedding in your templates. You use it like this:

```html
{% load html %}
{{my_model.content|html}}
```

The HTML processor provides the following functionality:

*   Expanding [[Permalinks]] to their full representation.
*   Thumbnailing embedded images using [django-optimizations](https://github.com/etianen/django-optimizations).
*   Marking the HTML as 'safe' for embedding in a HTML template.


## Processing HTML in your python code

You can also process HTML in your python code as follows:

```python
from cms import html

print html.process(my_model.content)
```