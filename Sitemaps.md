# Sitemap integration

Generating Google sitemap XML files is useful for helping search engines to find pages that would be otherwise inaccessible
within your site.

Django already comes with a sitemaps framework. The etianen-cms framework simply adds a few shortcuts and conventions to this.


## Installing the sitemaps framework

**Note:** If you create a [[default CMS project|Creating a new etianen-cms project]], then this will be installed for you.

The following steps will install the sitemaps framework:

1. Add `"cms.core"` to your `INSTALLED_APPS` settings.
2. Add the following lines to your root urlconf.

```python
# At the top of urls.py:
from cms.sitemaps import registered_sitemaps

# Inside the urlpatterns definition:
url(r"^sitemap.xml$", "django.contrib.sitemaps.views.index", {"sitemaps": registered_sitemaps}),
url(r"^sitemap-(?P<section>.+)\.xml$", "django.contrib.sitemaps.views.sitemap", {"sitemaps": registered_sitemaps}),
```


## Registering a model with the sitemaps framework

Any model that defines `get_absolute_url` can be registered with the sitemaps framework.
A good place to do this is under the model's definition in `models.py`.

```python
from cms import sitemaps

sitemaps.register(MyModel)
```


## Additional sitemap controls

If you register an SEO-friendly model with the sitemaps framework, then you'll get additional admin controls for
setting the sitemap priority and update frequency.  For more information, please read the [[Search Engine Optimization]] guide.