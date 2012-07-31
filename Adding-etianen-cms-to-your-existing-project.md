# Adding etianen-cms to your existing project

etianen-cms is designed to be moduler, so you can choose which parts of it to add to your existing project. If you
don't have an existing project, then please read the the [[Creating a new etianen-cms project]] guide instead.

Installing etianen-cms is a multi-stage process, and varies depending on which parts you wish to install. As such,
the installion guide has been split over several different wiki pages, listed below:


## Required installation steps for all modules

1. Install [Django](http://www.djangoproject.com/)
2. Install the [[CMS core app]]
3. Install [django-optimizations](https://github.com/etianen/django-optimizations)


## Optional installation steps

*   Install the [[Publication management]] feature.
*   Install the [[Permalinks]] feature.
*   Install the [[Search Engine Optimization]] feature.
*   Install the [[Rich text editors]] feature.
*   Install the [[Pagination]] helpers.


## Optional bundled apps

* [[CMS core app]]
* [[Pages app]]
* [[Media app]]
* [[Links app]]
* [[News app]]


## Optional recommended 3rd party apps

*   [django-reversion](https://github.com/etianen/django-reversion) - Version control and rollback
*   [django-usertools](https://github.com/etianen/django-usertools) - User management extensions
*   [django-historylinks](https://github.com/etianen/django-historylinks) - Automatic 301 redirects
*   [django-watson](https://github.com/etianen/django-watson) - Full text multi-table search
*   [South](http://south.aeracode.org/) - Database migrations