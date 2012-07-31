# Base model classes

As part of the [[Publication management]], [[Search Engine Optimization]], [[Sitemaps]] and [django-watson](https://github.com/etianen/django-watson)
integration, etianen-cms provides a number of base model classes that make your programming work easier.

For an up-to-date definition of these models, please read over the [CMS base models definition](https://github.com/etianen/cms/blob/master/src/cms/models/base.py).

Each of the models below describes it's characteristics as follows:

*   **Publication rules** - the logic that determines it's publication under the [[publication framework|Publication management]]
*   **Search adapter** - the search adapter that should be used when registering descendents of this class with [django-watson](https://github.com/etianen/django-watson).
*   **Sitemap adapter** - the sitemap class that should be used when registering descendents of this class with the [[sitemaps framework|Sitemaps]]. This is only relevant if you wish to subclass the sitemap with your own logic, since etianen-cms knows how to choose the correct sitemap adapter for decendants of it's built-in base models.
*   **Admin class** - the Django admin class that should be subclassed when registering this model with the Django admin.
*   **View class** - the [[generic view class|Base view classes]] that should be used to display this model.


## PublishedBase

The `cms.models.PublishedBase` class is the base class for integrating with the [[Publication management]] framework. It provides
no publication logic of it's own, but allows you to define your own set of publication rules.

*   **Publication rules** - none
*   **Search adapter** - `cms.models.PublishedBaseSearchAdapter`
*   **Sitemap adapter** - `cms.sitemaps.PublishedBaseSitemap`
*   **Admin class** - `cms.admin.PublishedBaseAdmin`
*   **View class** - `django.views.generic.DetailView`


## OnlineBase

The `cms.models.OnlineBase` class extends `PublishedBase` to add a base set of publication rules.

*   **Publication rules** - *published* if `is_online` is `True`.
*   **Search adapter** - `cms.models.OnlineBaseSearchAdapter`
*   **Sitemap adapter** - `cms.sitemaps.OnlineBaseSitemap`
*   **Admin class** - `cms.admin.OnlineBaseAdmin`
*   **View class** - `django.views.generic.DetailView`


## SearchMetaBase

The `cms.models.SearchMetaBase` class extends `OnlineBase`. This is the base class for integration with the
[[Search Engine Optimization]] framework.

*   **Publication rules** - as for `OnlineBase`.
*   **Search adapter** - `cms.models.SearchMetaBaseSearchAdapter`
*   **Sitemap adapter** - `cms.sitemaps.SearchMetaBaseSitemap`
*   **Admin class** - `cms.admin.SearchMetaBaseAdmin`
*   **View class** - `cms.views.SearchMetaDetailView`


## PageBase

The `cms.models.PageBase` class extends `SearchMetaBase`. This adds a common set of attributes used by models which
are rendered to a standalone HTML page. While not adding any additional functionality, it's a convenient base class
for many applications.

*   **Publication rules** - as for `OnlineBase`.
*   **Search adapter** - `cms.models.PageBaseSearchAdapter`
*   **Sitemap adapter** - `cms.sitemaps.PageBaseSitemap`
*   **Admin class** - `cms.admin.PageBaseAdmin`
*   **View class** - `cms.views.PageDetailView`

This class adds the following useful fields to `SearchMetaBase` with the following intents:

*   **title** - The title of the page.
*   **url_title** - The slug to use when generating URLs.
*   **short_title** - A shorter version of the title to use in navigation.

**Important:** `PageBase` does not define any unique constraints on the `url_title` property. It's up to you to add a
`unique_together` clause to the `Meta` definition for your `PageBase` subclasses to enforce your own URL uniqueness
logic.