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


## How it works

Each page in your site hierarchy is represented by a `Page` instance and an associated [[page content model|Page content models]].
The `Page` model represents the position of the page in the site hierarchy, while the page content model
represents everything that would typically be rendered as part of the page template. Thus, you can define as many
page content models as you need to represent the various templates in your site, using the flexibility of the Django
ORM system to define the fields you need. You can access the content model associated with a page via `page.content`. For more
information, please read the [[Page content models]] guide.

The pages app works alongside your standard Django urlconf. Any request that doesn't match an entry in the urlconf is caught by
the pages app, and matched against the page hierarchy. If a page matches *exactly*, then that page's content model is used
to render the page. Otherwise, the 404 error is allowed to propagate and trigger the standard Django error mechanisms.

Even if the incoming request matches an entry in the urlconf, the pages app still attempts to match the request path
against the site hierarchy, although the matched page may no longer match the path *exactly*. This allows you to use
the pages app to generate site navigation and breadcrumbs, and to highlight the user's location within this hierarchy.

A more advanced use would be to create `Page` instances that correspond exactly to entries in your urlconf, and use fields in the
page content model to supply text to content areas in the template. This hybrid approach allows you to avoid hardcoding content
areas in your templates, but should be used with caution as changing a page's `url_title` would lead the the urlconf entry
becomming uncoupled from it's intended `Page` instance.


## Using pages in your templates

Pages adds a `pages` context variable to all your templates that allows you to access the page hierarchy. This context variable
contains the following properties:

*   **homepage** - The site homepage.
*   **is_homepage** - Whether the *current* page is the site homepage.
*   **breadcrumbs** - A list of pages describing the route from the homepage to the *current* page.
*   **section** - The top-level page in the breadcrumbs. i.e. `{{pages.breadcrumbs.1}}`, or `None`.
*   **subsection** - The second-level page in the breadcrumbs. i.e. `{{pages.breadcrumbs.2}}`, or `None`.
*   **current** - The page which best matches the request URL.
*   **is_exact** - Whether the *current* page exactly matches the request path. If `False`, then the request path contains a suffix that could not be matched to the page.  

For example, to render the primary content of the current page in your templates, use the following code snippet:

```html
<div>
    {{pages.current.content.content_primary|html}}
</div>
```

For more information about the `html` filter, please see the [[Rich text editors]] guide.


### Rendering site navigation

You can render site navigation using the `navigation` template tag:

```html
{% load pages %}
<nav>
    {% navigation pages.homepage.navigation section=pages.homepage %}
</nav>
```

By passing different arguments to the navigation tag, you can render different types of navigation. For example, if you pass
`pages.section.navigation` to the tag, you'll render secondary navigation.

The `section` argument allows you to specify a top-level page to use in the navigation. For example, in the primary navigation
example above, we add the site homepage to the navigation as the section-level element. Whereas most navigation items will be considered
active if they *partially* match the current request path, section-level elements are only active if they *exactly* match
the current request path.

The generated navigation list will be a `<ul>` containing links. A link which represents an active navigation entry will
have the CSS class `here` appended. You can modify the navigation template by overriding `pages/navigation.html`. For complete
flexibility, you can use the `get_navigation` assignment tag to assign the list of navigation entries to a context variable to
render manually. Each navigation entry contains the following fields:

*   **title** - The title of the nav entry.
*   **url** - The URL of the nav entry.
*   **here** - A boolean flag representing whether the nav entry is active.
*   **page** - The `Page` instance corresponding to the nav entry.


### Rendering page breadcrumbs

You can render the current breadcrumb trail using the `breadcrumbs` template tag:

```html
{% load pages %}
<nav>
    {% breadcrumbs %}
</nav>
```

The generated breadcrumbs trail will be a series of inline links separated by `&rsaquo;` entities. You can modify the breadcrumbs
template by overriding `pages/breadcrumbs.html`.

If you wish to render the current breadcrumb trail, but leave it open for extending with your own generated breadcrumbs (for
example, to implement a complex [[page content model|Page content models]]), then pass the `extended` parameter to the template take like so:

```html
{% load pages %}
<nav>
    {% breadcrumbs extended=1 %}
    <a href="/some/url/">Foo</a> &rsaquo;
    Bar
</nav>
```


## Uses pages in your views

You can access the same `pages` context variable that's used in templates in any of your view code. Simply access `request.pages`
and you're good to go!

```python
def some_view(request):
    current_page = request.pages.current
```