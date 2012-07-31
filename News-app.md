# News app

The bundled news application adds a simple blogging engine to your site. Since each blog is implemented as a
[[page content model|Page content models]], you can add as many blogs as you want to your site, each on it's own URL.

**Features**:

*   Create multiple blogs, each with their own set of articles.
*   Tag each article with zero or more categories.
*   Assign one or more authors to each article.
*   Year, month and day-based article archive views.
*   Per-blog RSS feeds.

This app is not installed as part of the [[default CMS project|Creating a new etianen-cms project]], but can be easily enabled
when needed.


## Installing the news app

The following steps will install the news app:

1. Install the [[Pages app]].
2. Add `"cms.apps.news"` to your `INSTALLED_APPS` setting.


## Using the news app

The news app is implemented as a [[page content model|Page content models]]. Once installed, you'll be offered a choice to
create a news page whenever you add a new page to the site.

Having created one or more news pages, you can then use the CMS admin to create `Article` instances assigned to your news pages.
Each news page contains zero or more articles, and each article belongs to exactly one news page.


## Overriding the news templates

The news app templates are designed to be highly modular, so you should only need to override a small number of them to customize
your blog. All templates are contained within the [news app template directory](https://github.com/etianen/cms/tree/master/src/cms/apps/news/templates/news),
and their usage should be self-explanatory.


## Rendering a mini news feed

If you want to render a mini news feed on another page (e.g. your homepage), then you can do so using the `article_latest_list`
template tag:

```html
{% load news %}
{% article_latest_list limit=5 %}
```

By default, the `article_latest_list` tag will render articles taken from the first blog you created for your site. If
your site has multiple blogs, then you can specify the blog you wish to render by passing the blog's page id to `page` param:

```html
{% load news %}
{% article_latest_list 2 %}  {# Blog page id is assumed to be 5 %}
```

You can modify the mini news feed template by overriding `news/includes/article_latest_list.html`. For complete flexibility, you
can use the `get_article_latest_list` assignment tag to assign the queryset of latest articles to a context variable to render
manually.