# Scratch pad for notes


## Commands
### Running db migrations after changing model
```docker-compose run web python3 manage.py makemigrations viewer && python3 manage.py sqlmigrate viewer 0001 && python3 manage.py migrate```

### Dropping all the pgsql tables

```drop table viewer_duty CASCADE; drop table viewer_employee CASCADE; drop table viewer_employee_exposures CASCADE; drop table viewer_employment CASCADE; drop table viewer_employment_duties CASCADE; drop table viewer_employment_projects CASCADE; drop table viewer_project CASCADE; drop table viewer_tech CASCADE; drop table viewer_techfield CASCADE;```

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

```
postgres-# \d viewer_duty
 id          | integer                |           | not null | nextval('viewer_duty_id_seq'::regclass)
 description | character varying(256) |           | not null | 

postgres-# \d viewer_employment
 id           | integer                |           | not null | nextval('viewer_employment_id_seq'::regclass)
 company_name | character varying(128) |           | not null | 
 job_title    | character varying(64)  |           | not null | 
 start_date   | date                   |           | not null | 
 end_date     | date                   |           | not null | 
 leave_reason | character varying(512) |           | not null | 
```

```
postgres=# SELECT * from viewer_employment;
 id | company_name |   job_title    | start_date |  end_date  |        leave_reason        
----+--------------+----------------+------------+------------+----------------------------
  1 | AB Corp      | Button Smasher | 2020-01-21 | 2020-01-01 | Better Button Smashing Job
(1 row)

postgres=# SELECT * from viewer_employment_duties;
 id | employment_id | duty_id 
----+---------------+---------
  1 |             1 |       1
  2 |             1 |       2
  3 |             1 |       3
(3 rows)

postgres=# SELECT * from viewer_duty;
 id | description  
----+--------------
  1 | Test Duty
  2 | Another Duty
  3 | Last Duty
(3 rows)

postgres=# 

```