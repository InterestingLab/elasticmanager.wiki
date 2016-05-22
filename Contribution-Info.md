# Contribution Info

## Get Started

### Step 1 : Clone elasticmanager project

```
git clone https://github.com/InterestingLab/elasticmanager.git
```

### Step 2 : Install Dependencies

```
cd elasticmanager

pip install -r requirements/dev.txt
```

### Step 3 : Init Database

```
python manage.py migrate
```

### Step 4 : Start Application

```
cd elasticmanager

# Start Web
python manage.py runserver 0.0.0.0:8080

# Start Celery Task Scheduler & Worker
celery -A elasticmanager worker --loglevel=INFO
celery beat -A elasticmanager --loglevel=INFO
```

---

---

---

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