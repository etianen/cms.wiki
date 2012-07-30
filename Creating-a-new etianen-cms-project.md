# Creating a new etianen-cms project

The easiest way to get starting with etianen-cms is with a clean new project. If you want to integrate etianen-cms with an
existing Django project, then you should check out the more advanced [[Adding etianen-cms to your existing project]] guide.


## Installing etianen-cms

etianen-cms and it's dependencies can be installed system-wide as follows:

1. Checkout the latest etianen-cms release and copy or symlink the `src/cms` directory into your `PYTHONPATH`.
2. Checkout the latest [django-optimizations](https://github.com/etianen/django-optimizations) release and copy or symlink the `src/optimizations` directory into your `PYTHONPATH`.
3. Checkout the latest [django-reversion](https://github.com/etianen/django-reversion) release and copy or symlink the `src/reversion` directory into your `PYTHONPATH`.
4. Checkout the latest [django-usertools](https://github.com/etianen/django-usertools) release and copy or symlink the `src/usertools` directory into your `PYTHONPATH`.
5. Checkout the latest [django-historylinks](https://github.com/etianen/django-historylinks) release and copy or symlink the `src/historylinks` directory into your `PYTHONPATH`.
6. Checkout the latest [django-watson](https://github.com/etianen/django-watson) release and copy or symlink the `src/watson` directory into your `PYTHONPATH`.
7. Download the latest [South](http://south.aeracode.org/) release and copy or symlink the `south` directory into your `PYTHONPATH`.

*Note:* Steaps 3-7 of the above are optional, but these additional libraries provide a lot of extra functionality. If you want to
work with a more minimal installation, checkout the more advanced [[Adding etianen-cms to your existing project]] guide.