# Publication management

An important part of CMS functionality is the ability to work on pages and preview them online before releasing them. etianen-cms
includes a publication management framework that can be integrated with any Django app, and comes pre-integrated with the built-in
[[Pages app]].


## Publication management concepts

A database model that's integrated with the publication framework defines rules that determine whether it should be considered
*published* or *unpublished*. These rules can be custom-defined for each model, but etianen-cms provides a number of [[Base model classes]]
that can make your life easier.

A model that's *published* is viewable by everyone. An *unpublished* model is only viewable by a logged-in admin user by visiting
it's public URL with `?preview=1` appended. You can quickly access this preview URL by clicking on the *View on site* link from within
an integrated model's admin.


## Installing the publication management framework

**Note:** If you create a [[default CMS project|Creating a new etianen-cms project]], then this will be installed for you.

The following steps will install the publication management framework:

1. Add `"cms.core"` to your `INSTALLED_APPS` settings.
2. Add `"cms.middleware.PublicationMiddleware"` to your `MIDDLEWARE_CLASSES` setting.


## Integrating a model with publication management

The simplest way to integrate a model with publication management is to subclass `OnlineBase`. For example:

```python
from cms.models import OnlineBase

class MyModel(OnlineBase):
    name = models.CharField(max_length=100)
    
``` 

This model will have an additional `BooleanField` called `is_online`, which is `True` by default. If `False`, then the model
will be placed in an *unpublished* state.

To integrate this model with the admin preview functionality, be sure to register it with a subclass of `OnlineBaseAdmin` like so:

```python
from django.contrib import admin
from cms.admin import OnlineBaseAdmin

class MyModelAdmin(OnlineBaseAdmin):
    fieldsets = (
        (None, {
            "fields": ("name",),
        },
        OnlineBaseAdmin.PUBLICATION_FIELDS,
    ) 
    
admin.site.register(MyModel, MyModelAdmin)
```


## Defining additional publication rules

Beyond a simple checkbox, you can define additional rules that will be used to determin the `published` state of your model.
For example, let's add another checkbox field to our model class, and require that both checkboxes are checked for the model to
be *published*.

```python
from cms.models import OnlineBase, OnlineBaseManager

class MyModelManager(OnlineBaseManager):
    def select_publised(queryset):
        return super(MyModelManager, self).select_published(queryset).filter(
            is_really_published = True,
        )

class MyModel(OnlineBase):
    objects = MyModelManager()
    name = models.CharField(max_length=100)
    is_really_published = models.BooleanField(default=True)
    
``` 


## Defining publication rules from scratch

So far, all our examples have inherited from `OnlineBase`, which provides a simple checkbox field to determine the *published*
state of your model. If you want to define a custom set of publication rules that don't involve this checkbox, then simply
derive your model from `PublishedBase` instead:

```python
from cms.models import PublishedBase, PublishedBaseManager

class MyModelManager(PublishedBaseManager):
    def select_publised(queryset):
        return queryset  # TODO: Custom publication logic here.

class MyModel(PublishedBase):
    objects = MyModelManager()
    name = models.CharField(max_length=100)
    
```