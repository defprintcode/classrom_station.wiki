# Install django
1. Create proyect:    
`django-admin startproject ["ur name proyect"]`
3. For run server:    
`python manage.py runserver`

# Applications
Modular functions for django gloval app
1. For create applications    
`django-admin startapp`
2. add new folder to proyect    
Make new file   `__init__.py`

## Create Urls and views
1. Add new file `views.py`    
`from django.views.generic import (`    
    `TemplateView,`    
    `ListView,`    
`)  `  
`class IndexView(TemplateView):
    template_name = "home/index.html"
`    
2. Add in proyect path `urls.py`    
`path('', include('applications.home.urls')),`
3. Add new file appfolder `urls.py`
`from django.urls import path`    
`from . import views`    
`app_name = "home_app"`    
`urlpatterns = [`    
    `path('index', views.IndexView.as_view(), name='index'),`    
    `path('libros', views.ListaLibros.as_view(), name='libros'),`    
`]`    

## Manage arrays in views
In `views.py`    
`class ListaLibros(ListView):`         
`template_name = 'home/lista.html'`    
In template file    
`    {% for l in libros %}`    
    `<p>{{ l }}</p>`    
    `{% endfor %}`    