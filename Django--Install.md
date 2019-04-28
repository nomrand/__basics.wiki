# Intro(DjangoGirls)
## Create Project
```
[PATH]\django-admin.exe startproject [Project-name]
```

### edit settings.py
* LANG & TIMEZONE
```
LANGUAGE_CODE = 'ja'
TIME_ZONE = 'UTC'
```

* STATIC
```
STATIC_URL = '/static/'
STATIC_ROOT = os.path.join(BASE_DIR, 'static')
```

### DB init
* migrate
```
python manage.py migrate
```
*may need install [sqlparse] package*

### Web Server init
* start-up test
```
python manage.py runserver
```
then,

connect to [http://127.0.0.1:8000/] by browser