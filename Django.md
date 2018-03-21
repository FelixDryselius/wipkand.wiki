# Förklaring av vad filerna som skapas när ett nytt Django-projekt görs:
***
The outer **mysite/** root directory is just a container for your project. Its name doesn’t matter to Django; you can rename it to anything you like.

**manage.py:** A command-line utility that lets you interact with this Django project in various ways. You can read all the details about manage.py in django-admin and manage.py.

The **inner mysite/** directory is the actual Python package for your project. Its name is the Python package name you’ll need to use to import anything inside it (e.g. mysite.urls).

**mysite/__init__.py:** An empty file that tells Python that this directory should be considered a Python package. If you’re a Python beginner, read more about packages in the official Python docs.
mysite/settings.py: Settings/configuration for this Django project. Django settings will tell you all about how settings work.

**mysite/urls.py:** The URL declarations for this Django project; a “table of contents” of your Django-powered site. You can read more about URLs in URL dispatcher.

**mysite/wsgi.py:** An entry-point for WSGI-compatible web servers to serve your project. See How to deploy with WSGI for more details.

Källa: https://docs.djangoproject.com/en/2.0/intro/tutorial01/

Three-step guide to making model changes:

* Change your models (in models.py).
* Run python manage.py makemigrations to create migrations for those changes
* Run python manage.py migrate to apply those changes to the database.



# How URLs are treated in django  
[https://docs.djangoproject.com/en/2.0/topics/http/urls/#how-django-processes-a-request](https://docs.djangoproject.com/en/2.0/topics/http/urls/#how-django-processes-a-request)
***
_CODE:_  
from django.urls import path  
from . import views  

urlpatterns = [  
    path('articles/2003/', views.special_case_2003),  
    path('articles/\<int:year\>/', views.year_archive),  
    path('articles/\<int:year\>/\<int:month\>/', views.month_archive),  
    path('articles/\<int:year\>/\<int:month\>/\<slug:slug\>/', views.article_detail),  
]  
_Notes:_

* To capture a value from the URL, use angle brackets.
* Captured values can optionally include a converter type. For example, use <int:name> to capture an integer parameter. If a converter isn’t included, any string, excluding a / character, is matched.
* There’s no need to add a leading slash, because every URL has that. For example, it’s articles, not /articles.

Example requests:

* A request to /articles/2005/03/ would match the third entry in the list. Django would call the function views.month_archive(request, year=2005, month=3).
* /articles/2003/ would match the first pattern in the list, not the second one, because the patterns are tested in order, and the first one is the first test to pass. Feel free to exploit the ordering to insert special cases like this. Here, Django would call the function views.special_case_2003(request)
* /articles/2003 would not match any of these patterns, because each pattern requires that the URL end with a slash.
* /articles/2003/03/building-a-django-site/ would match the final pattern. Django would call the function views.article_detail(request, year=2003, month=3, slug="building-a-django-site").