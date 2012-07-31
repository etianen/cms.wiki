# Links app

The optional links app allows you to create pages in your site hierarchy that immediately redirect the user to another URL.
This can be useful to allow pages to appear twice in your site hierarchy without content duplication, or to link to an
external URL in your site navigation.

This app is not installed as part of the [[default CMS project|Creating a new etianen-cms project]], but can be easily enabled
when needed.


## Installing the links app

The following steps will install the links app:

1. Install the [[Pages app]].
2. Add `"cms.apps.links"` to your `INSTALLED_APPS` setting.


## Using the links app

The links app is implemented as a [[page content model|Page content models]]. Once installed, you'll be offered a choice to
create a link page whenever you add a new page to the site.