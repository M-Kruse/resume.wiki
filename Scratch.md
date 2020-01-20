# Scratch pad for notes


## Commands
### Running db migrations after changing model
```docker-compose run web python3 manage.py makemigrations viewer && python3 manage.py sqlmigrate viewer 0001 && python3 manage.py migrate```

## Loading initial data via fixture
https://docs.djangoproject.com/en/3.0/howto/initial-data/

## Model Relationships
https://docs.djangoproject.com/en/3.0/topics/db/models/#relationships
https://docs.djangoproject.com/en/3.0/topics/db/examples/many_to_many/