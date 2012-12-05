# Page content models

In etianen-cms, all page templates are represented by Django models. These are known as *page content models*.

The [[default CMS project|Creating a new etianen-cms project]] creates one page content model, with a single content area called
`content_primary`.  In the default CMS project, you find this under `apps/site/models.py`.

```python
from cms.models import HtmlField
from cms.apps.pages.models import ContentBase

class Content(ContentBase):
    
    content_primary = HtmlField(
        "primary content",
        blank = True
    )
```

Each `Page` instance in your site will have a single page content model associated with it. You can access the content model
associated with a page instance via `page.content`. For more information, please read the [[Pages app]] guide.


## Creating new page content models

You can create another page content model by defining another model. Here's a different page content model with two
content areas and a tagline.

```python
class CustomContent(ContentBase):
    
    tagline = models.CharField(
        max_length = 100,
    )
    
    content_primary = HtmlField(
        "primary content",
        blank = True
    )
    
    content_secondary = HtmlField(
        "primary content",
        blank = True
    )
```

Now that you've added a new page content model to your project, you'll be given the option to use it when you create a new
page using the CMS admin. For more information about `HtmlField`, please see the [[Rich text editors]] guide.

Page content models support ManyToManyFields, with filter_horizontal as an optional extra. Here's a content model with a ManyToManyField.

```python
class CustomContent(ContentBase):
    
    promotions = models.ManyToManyField(
        Promotion
    )

    filter_horizontal = ("promotions",)
```


## Modifying existing page content models

If you've just created a [[default CMS project|Creating a new etianen-cms project]] and want to modify the built-in page content model,
or have an existing project and you need to add or remove fields, then you can simply edit the model definitions in your code.

Migrating databases used to be difficult, but thanks to [South](http://south.aeracode.org/) it's now easy. If you've just
created a [[default CMS project|Creating a new etianen-cms project]], then you'll already have South installed, so you 
can migrate your model changes by running the following management commands:

```python
./manage.py schemamigration site --auto
./manage.py migrate site
```

If you don't know how South works, then it's well worth heading down to their site to [read over the documentation](http://south.aeracode.org/).


## Defining HTML templates

It's not enough to simply create new page content models - you'll also want to create some custom HTML layouts to be used by these templates.

When a page content model is rendered, it looks for Django template files in the following order:

```python
(
    "{app_label}/{model_name}.html",
    "{app_label}/base.html",
    "base.html",
)
```

For example, a model named `CustomContent` in the `site` app would try to render the following templates:

```python
(
    "site/customcontent.html",
    "site/base.html",
    "base.html",
)
```


## A basic HTML template

A basic template file for our `CustomContent` model might look like this (inheriting from a default CMS `base.html` file):

```html
{% extends "base.html" %}

{% block header_group %}
    <hgroup>
        {{block.super}}
        <h2>{{pages.current.content.tagline}}</h2>
    </hgroup>
{% endblock %}

{% block content_primary %}
    {# This block is a repeat of the same block found in "base.html", included here for completeness. #}
    {{pages.current.content.content_primary|html}}
{% endblock %}

{% block content_secondary %}
    {{pages.current.content.content_secondary|html}}
{% endblock %}
```

This template should be saved as `site/customcontent.html`, thus linking it to the `CustomContent` model.

For a description of the `pages` context object and the `html` filter, please check the [[Pages app]]
and [[Rich text editors]] guides.


## Advanced page content customization

As well as using page content models to represent custom templates, you can declare additional class attributes
which further customize their behaviour.

*   **icon** - A 64x64 pixel PNG used to represent the content model in the CMS admin.
*   **classifier** - A label used to categorise this content model in the CMS admin.
*   **urlconf** - The name of a custom urlconf to use when dispatching requests to this content model.
*   **fieldsets** - An admin fieldset definition for the fields in this content model.
*   **robots_index** - A boolean flag indicating whether pages of this type should appear in search results and sitemaps.

An example of how to use these parameters can be seen in the [models.py file for the Links app](https://github.com/etianen/cms/blob/master/src/cms/apps/links/models.py).

For a really complex example of how to implement a page content model, check out the [code for the bundled news app](https://github.com/etianen/cms/tree/master/src/cms/apps/news).