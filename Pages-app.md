# Pages app

The pages app provides hierarchal page management with no depth limit. It supports unlimited content templates and
the ability to generate site navigation from the page tree.

Once installed, the CMS admin homepage will have it's *recent changes* module replaced with a page management module.


## Installing the pages app

**Note:** If you create a [[default CMS project|Creating a new etianen-cms project]], then this will be installed for you.

The following steps will install the pages app:

1. Install the [[CMS core app]].
2. Install the [[Publication management]] feature.
3. Install the [[Permalinks]] feature.
4. Optionally install the [[Search Engine Optimization]] feature.
5. Add `"cms.apps.pages"` to your `INSTALLED_APPS` setting.
6. Add `"cms.apps.pages.context_processors.pages"` to your `TEMPLATE_CONTEXT_PROCESSORS` setting.
7. Add `"cms.apps.pages.middleware.PageMiddleware"` to your `MIDDLEWARE_CLASSES` setting.


