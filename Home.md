## Welcome to the django wiki!

install python

install pip

install virutalenv wrapper

- pip install virtualenvwrapper-win

mkvirtualenv py1 (inside projects directory but its installed globally)

workon py1

pip install django

pip install djangorestframework


pip install django-cors-headers

INSTALLED_APPS = (
    ...
    'corsheaders',
    ...
)


django-admin startproject myproject

python manage.py startapp webapp

//run server

python manage.py runserver

python manage.py createsuperuser --username=admin --email=siva@gmail.com

asks password 8 characters abc123!!

in installed apps of settings include
'rest_framework',
'webapps',


python manage.py makemigrations

python manage.py migrate




