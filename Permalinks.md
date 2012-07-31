# Permalinks

The URLs of models can change from time to time, either because you've changed your `urls.py` definition, or
a human has saved changes to the model that influence it's URL. Because of this, it's useful to have a way of
referring to a model via a URL that will never change during it's lifetime. These are called *permalinks*.

etianen-cms includes a framework for generating permalinks to models, and expending them on demand in your templates.


## Installing the permalinks framework

**Note:** If you create a [[default CMS project|Creating a new etianen-cms project]], then this will be installed for you.

The following steps will install the permalinks framework:

1. Add `"cms.core"` to your `INSTALLED_APPS` settings.
2. Add the following lines to your root urlconf.

```python
# Inside the urlpatterns definition:
url(r"^r/(?P<content_type_id>\d+)-(?P<object_id>[^/]+)/$", "django.contrib.contenttypes.views.shortcut", name="permalink_redirect"),
```


## How permalinks are used

Permalinks are used in a few places in etianen-cms. Primarily, they're used by [[Rich text editors]] as follows:

*   When you embed a file link using the file browser, a *permalink* is embedded rather than a direct link to that file.
*   When you embed an image using the image browser, a *permalink* is embedded rather than a direct link to that image.

This is important, as it allows the file path on disk to be updated with a new version of file the and avoid breaking
any existing links to that file.

When you embed rich text content in a template using the `html` [[template filter|Template tags]], then any permalinks will be expanding to their
full version.


## What happens when a user visits a permalink?

If a user visits a permalink directly, their browser will be instantly redirected to the expanded version of the permalink. However,
this is rarely the case, since etianen-cms works to expand all permalinks before they're shown to frontend users.


## Using permalinks in your python code

You can use permalinks in your python code via the following API:

```python
from cms import permalinks

# Create a permalink for a given model.
permalink = permalinks.create(my_model)

# Resolve a model from the given permalink.
model = permalinks.resolve(permalink)

# Expand a permalink into a full URL.
url = permalinks.expand(permalink)
```


## Using permalinks in your templates

You can use permalinks in your Django templates via the following filters:

```html
{% load permalinks %}

{# Output a permalink for the given model. #}
{{my_model|permalink}}

{# Output a full permalink, including protocol and domain #}
{% permalink_absolute my_model %}
```