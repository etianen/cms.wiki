# Pagination helpers

While not a core part of CMS functionality, pagination is used in a lot of sites and so merits it's own set of helpers.

Django already comes with a pagination framework. The etianen-cms helpers simply add a few shortcuts and conventions to this.


## Installing the pagination helpers

**Note:** If you create a [[default CMS project|Creating a new etianen-cms project]], then this will be installed for you.

The following steps will install the sitemaps framework:

1. Add `"cms.core"` to your `INSTALLED_APPS` settings.


## Paginating models in your templates

Depending on your coding style, you may prefer to perform the pagination logic in your views. However, it's also possible
to paginate a queryset of Django models in your templates as follows:

```html
{% load pagination %}

{% paginate object_list per_page=10 key="page" as object_page %}
```

The `per_page` and `key` parameters are optional. The `page` parameter specifies the name of the GET parameter used to represent
the page number.

This approach has the advantage of allowing you to specify parameters such as page size in your templates, since this is
arguably a part of the template logic.


## Rendering the pagination

Irrespective of whether you paginate your models in the view or the template, you render the pagination in the same way:

```html
{% if object_page.object_list %}

    {# Iterate over the page of objects. #}
    {% for object in object_list %}
        <p>{{object}}</p>
    {% endfor %}
    
    {# Render the pagination. #}
    {% pagination object_page %}
    
{% endif %}
```


## Customizing the pagination template

The `pagination` tag uses the `pagination/pagination.html` template to render it's pagination links. Using the
[base CMS pagination template](https://github.com/etianen/cms/blob/master/src/cms/templates/pagination/pagination.html)
as reference, simply override this template with your own.