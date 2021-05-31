### python decouple

> Web applications relies on several number of parameters to run properly on different environments. To name a few from a Django app settings: database url, password, secret key, debug status, email host, allowed hosts. Most of these parameters are environment-specific. On a development environment you might want to run your application with debug mode on. Also, it’s a clever idea to keep your secret key in a safe place (not in your git repository).

> Python Decouple is a great library that helps you strictly separate the settings parameters from your source code. The idea is simple: Parameters related to the project, goes straight to the source code. Parameters related to an instance of the project, goes to an environment file. 

` $ pip install python-decouple `

Let’s consider the following 'settings.py` file, to explain how to use the library.

```
import os

BASE_DIR = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
SECRET_KEY = '3izb^ryglj(bvrjb2_y1fZvcnbky#358_l6-nn#i8fkug4mmz!'
DEBUG = True
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'HELLO_DJANGO',
        'USER': 'U_HELLO',
        'PASSWORD': 'hA8(scA@!fg3*sc&xaGh&6%-l<._&xCf',
        'HOST': '127.0.0.1',
        'PORT': '',
    }
}
```

If you are working with Git, update your `.gitignore` adding the `.env` file so you don’t commit any sensitive data to your remote repository.

Now import the library:
```
from decopule import config
```
Retrieve the settings parameters:

```
import os
from decouple import config

BASE_DIR = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
SECRET_KEY = config('SECRET_KEY')
DEBUG = config('DEBUG', cast=bool)
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': config('DB_NAME'),
        'USER': config('DB_USER'),
        'PASSWORD': config('DB_PASSWORD'),
        'HOST': config('DB_HOST'),
        'PORT': '',
    }
}
```

#### Casting the data
Attention to the cast argument. Django expects DEBUG to be a boolean. In a similar way it expects EMAIL_PORT to be an integer.

```
DEBUG = config('DEBUG', cast=bool)
EMAIL_PORT = config('EMAIL_PORT', cast=int)
```


```
from decouple import config, Csv

ALLOWED_HOSTS = config('ALLOWED_HOSTS', cast=Csv())
```

#### Default values
You can add an extra argument to the `config` function, to define a default value, in case there is an undefined value in the `.env` file.

```
DEBUG = config('DEBUG', default=True, cast=bool)
```

#### Overriding config files
In case you want to temporarily change some of the settings parameter, you can override it with environment variables:

```
DEBUG=False python manage.py
```

### Deploying to Heroku
If you are deploying your application to Heroku using Git, you can’t have an .env file in your project root. That’s not a problem, because Python Decouple will retreive the environment variables, and Heroku let you define those variables on it’s dashboard.

Inside Heroku’s dashboard, first select your app and click on the Settings tab.

![heroku](https://simpleisbetterthancomplex.com/media/2015-11-26-package-of-the-week-python-decouple/heroku-settings.png)

Inside the Settings tab click on the Reveal Config Vars button and add your variables as you would do in the .env file.

![config vars](https://simpleisbetterthancomplex.com/media/2015-11-26-package-of-the-week-python-decouple/heroku-config.png)