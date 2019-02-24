## Install Airflow
### Install the packages needed
Generally used
```
pip install apache-airflow[celery,postgres,rabbitmq]
```
See the [official website](https://airflow.apache.org/installation.html) for more details

## Install PostgreSQL
See [Wiki: Install PostgreSQL](https://github.com/sainas/AnimeToday/wiki/Install-PostgreSQL-on-Ubuntu)
## Install Celery
## Install RabbitMQ
See [Wiki: Install RabbitMQ](https://github.com/sainas/AnimeToday/wiki/Install-RabbitMQ-on-Ubuntu)
## Airflow configuration
change `airflow.cfg`

```
executor = CeleryExecutor

sql_alchemy_conn = postgresql+psycopg2://<your host>

broker_url = amqp://admin:rabbitmq@<your host>:5672/airflow-rabbitmq

result_backend =  amqp://admin:rabbitmq@<your host>:5672/airflow-rabbitmq
```
## Launch Airflow scheduler
```
# initialize the database
airflow initdb

# start the web server, default port is 8080
airflow webserver -p 8080

# start the scheduler
airflow scheduler
```
### Troubleshooting
#### pendulum
```
error: can't copy 'pendulum/formatting': doesn't exist or not a regular file
```
See https://github.com/sdispater/pendulum/issues/185#issuecomment-384834891
```
pip install -U setuptools
```

#### GPL dependency 

```
RuntimeError: By default one of Airflow's dependencies installs a GPL dependency (unidecode). To avoid this dependency set SLUGIFY_USES_TEXT_UNIDECODE=yes in your environment when you install or upgrade Airflow. To force installing the GPL version set AIRFLOW_GPL_UNIDECODE
```
See the official website: https://airflow.apache.org/installation.html
```
export SLUGIFY_USES_TEXT_UNIDECODE=yes
```
#### Webserver fail because Connection in Use
 [Gunicorn Connection in Use: ('0.0.0.0', 5000)](https://stackoverflow.com/questions/16756624/gunicorn-connection-in-use-0-0-0-0-5000)

```
sudo fuser -k 5000/tcp
```
This will kill all process associated with port 5000

## Set Up Airflow Workers
### Install Airflow on Worker nodes
pip install apache-airflow[celery,jdbc,password,postgres,rabbitmq,s3,ssh]

### configuration
change `airflow.cfg`
```
executor = CeleryExecutor

sql_alchemy_conn = postgresql+psycopg2://<your host>

broker_url = amqp://admin:rabbitmq@<your host>:5672/airflow-rabbitmq

result_backend =  amqp://admin:rabbitmq@<your host>:5672/airflow-rabbitmq
```
## Launch worker
```
airflow worker
```
### Troubleshooting
If tons of error show up continuously, try
```
pip uninstall librabbitmq
```