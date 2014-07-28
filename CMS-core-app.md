# CMS core app

The CMS core app doesn't add any out-the-box functionality to your site. It contains the common set of features used by
the other built-in apps, as well as providing the functionality that allows the various etianen-cms frameworks to work.


## Installation

**Note:** If you create a [[default CMS project|Creating a new etianen-cms project]], then this will be installed for you.

The following steps will install the core cms app:

1. Run `pip install etianen-cms` to install the core libraries. To install all the optional dependencies, run `pip install etianen-cms[full]`.
2. Add `"cms.core"` to your `INSTALLED_APPS` settings.
3. Add `"cms.apps.pages.context_processors.settings"` to your `TEMPLATE_CONTEXT_PROCESSORS` setting.
4. Add `"django.core.context_processors.request"` to your `TEMPLATE_CONTEXT_PROCESSORS` setting.


## CMS features

By installing the core CMS app, you gain access to the following optional features. Please read their relevant wiki
pages for installation and usage notes:

* [[Publication management]]
* [[Search Engine Optimization]]
* [[Sitemaps]]
* [[Rich text editors]]
* [[Permalinks]]
* [[Pagination]]