## What is Django?

High-level Python web framework Django promotes quick development and streamlined, practical design. It is freeing you up to concentrate on building your app without inventing any logic/methods again. The best Side of Django is being open source and free. 

One of the most crucial components of Django's MVT Structure are templates. In Django, a template is essentially written in a.html file using HTML, CSS, and Javascript. The Django framework processes and produces dynamic HTML web pages that are visible to end users with efficiency. In the project, templates were used to create a frontend and a layout for our website because Django mostly functions with a backend. Depending on our requirements, different ways are used to incorporate the template into our website.

## How to Start the First Project with Django?

First, we need to control the phyton version by using the phyton3 command

In my case the version information is displayed below;

`Python 3.10.7 (v3.10.7:6cc6b13308, Sep  5 2022, 14:02:52) [Clang 13.0.0 (clang-1300.0.29.30)] on darwin`
`Type "help", "copyright", "credits" or "license" for more information.`

The database was set up by using MySQL by using VS code extension. DB settings configured by settings file. Dockerization completed by using Docker application.

After that, Django is installed by using 

`python3 -m pip install Django`

To start the project below command used;

`django-admin startproject <Infopack>`

After running that command the default project structure was created.

setup/
│
├── setup/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
└── manage.py

We will build our project on this project structure.



