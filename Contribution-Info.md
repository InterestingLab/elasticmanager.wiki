# Contribution Info

## Coding Style

check coding style:

```
# cd to project root dir
$ flake8 --first .
```

Install flake8 in git:
```
$ flake8 --install-hook
$ git config flake8.strict true
```

flake8 Setuptools integration. https://flake8.readthedocs.io/en/latest/setuptools.html

```
$ python setup.py flake8
```

## Docs


## Development Tips

### How to Update Models to Database ?

```
$ python manage.py makemigrations
$ python manage.py migrate
```

### Using Django Shell to Debug

```
$ python manage.py shell
```

see [more detail](https://docs.djangoproject.com/en/1.9/intro/tutorial02/#playing-with-the-api)