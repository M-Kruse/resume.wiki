# Scratch pad for notes


## Commands
### Running db migrations after changing model
```docker-compose run web python3 manage.py makemigrations viewer && python3 manage.py sqlmigrate viewer 0001 && python3 manage.py migrate```

## Loading initial data via fixture
https://docs.djangoproject.com/en/3.0/howto/initial-data/

## Model Relationships
https://docs.djangoproject.com/en/3.0/topics/db/models/#relationships
https://docs.djangoproject.com/en/3.0/topics/db/examples/many_to_many/



## Outputs
```
In [1]: from viewer.models import Employment                                                                                                      

In [2]: e1 = Employment(company_name="AB Corp", job_title="Button Masher", start_date="01-01-2020", end_date="01-01-2020", leave_reason="better bu
   ...: tton mashing job")                                                                                                                        

In [3]: e1.save                                                                                                                                   
Out[3]: <bound method Model.save of <Employment: AB Corp>>

In [4]:   
```