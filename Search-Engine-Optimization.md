# Seach Engine Optimization

Many consider Search Engine Optimization (SEO) to be a key component of any 'serious' CMS. etianen-cms makes this easy for
you by providing an SEO framework that can be easily integrated with your Django apps, and comes pre-integrated with the built-in
[[Pages app]].


## Installing the SEO framework

**Note:** If you create a [[default CMS project|Creating a new etianen-cms project]], then this will be installed for you.

The following steps will install the SEO framework:

1. Install the [[Pages app]].
2. Add the following template tags to the `<head>` section of your page templates.

```html
{% load pages %}
<meta name="keywords" content="{% block meta_keywords %}{% meta_keywords %}{% endblock %}">
<meta name="description" content="{% block meta_description %}{% meta_description %}{% endblock %}">
<meta name="robots" content="{% block meta_robots %}{% meta_robots %}{% endblock %}">
<title>{% block title %}{% title %}{% endblock %}</title>
```

The names of the block tags aren't critical for the SEO framework to function, but the SEO template tags must be included in
the markup.


## Defining an SEO-friendly model

To integrate a model with the SEO framework, simply subclass it from `SearchMetaBase`:

```python
class MyModel(SearchMetaBase):
    name = models.CharField(max_length=100)
    def __unicode__(self):
        return self.name
```

To integrate the admin SEO controls, make sure to register your model with a subclass of `SearchMetaBaseAdmin`:

```python
from django.contrib import admin
from cms.admin import SearchMetaBaseAdmin

class MyModelAdmin(SearchMetaBaseAdmin):
    fieldsets = (
        (None, {
            "fields": ("name",),
        },
        SearchMetaBaseAdmin.PUBLICATION_FIELDS,
        SearchMetaBaseAdmin.SEO_FIELDS,
    ) 
    
admin.site.register(MyModel, MyModelAdmin)
```

**Note:** Since `SearchMetaBase` is a subclass of `OnlineBase`, all SEO-friendly models will be integrated with the [[Publication management]]
framework too.


## Using SEO-friendly models in views

The easiest way to use an SEO-friendly model in a view is render it using a subclass of `SearchMetaDetailView`.

```python
from cms.views import SearchMetaDetailView

class MyModelDetailView(SearchMetaDetailView):
    model = MyModel
```

If you don't like using class-based generic views, then you'll need to manually inject the SEO context variables into the
template context, like this:

```python
from django.views import get_object_or_404, render

def my_model_detail(request, pk):
    my_model = get_object_or_404(MyModel, pk=pk)
    context = {
        "my_model": my_model,
    }
    context.update(my_model.get_context_data())
    return render(request, "template_name.html", context)
```

Or, more simply:

```python
def my_model_detail(request, pk):
    my_model = get_object_or_404(MyModel, pk=pk)
    return my_model.render(request, "template_name.html", {
        "my_model": my_model,
    })
```


## Context variables set by the SEO framework

There's nothing magic about the SEO framework. It works by setting a number of context variables in your templates which
are then interpreted by the SEO template tags.

For reference, the context variables used are as follows:

*   **meta_description** - The content of the `<meta name="description">` tag.
*   **meta_keywords** - The content of the `<meta name="keywords">` tag.
*   **robots_index** - A boolean flag indicating whether INDEX should be set in the `<meta name="robots">` tag.
*   **robots_archive** - A boolean flag indicating whether ARCHIVE should be set in the `<meta name="robots">` tag.
*   **robots_follow** - A boolean flag indicating whether FOLLOW should be set in the `<meta name="robots">` tag.
*   **title** - The content of the `<title>` tag. 
*   **header** - The intended content of the page content `<h1>` tag. Use of this is optional and at the discretion of the template writer.