DOCUMENTATION
=============

API
---

GRIP API is accessable only from localhost of GRIP. API is written in Flask web framework and deployed with WSGI module in Apache.

### ROUTES

To find list of all found groups with reason for putting together:

	/grip/groups/list

To find groups, which contain given IP address:

	/grip/groups/<ip>

To find all IP addresses, which are part of given ID of group:

	/grip/group/<id>

Response is in format of list of found IDs of groups and reason to create the group or list of IP addresses in group. 


SUPERVISOR
----------

Configuration files are placed in `/etc/supervisor.d/` directory as files `*.ini`. Every configuration file contains:

* name of process,
* command to run,
* home directory,
* attributes setting after-start trigger and count of attempts,
* user,
* log files.

Example of configuration file:

    [program:supervisor_grip_celery]
    command=celery -A tasks.app -Q celery worker --loglevel=INFO
    directory=/home/grip
    autostart=true
    autorestart=true
    startretries=3
    user=root
    stderr_logfile=/var/log/grip/celery.err.log
    stdout_logfile=/var/log/grip/celery.out.log


RABBITMQ
--------

Exchange *celery* and queue *celery* was created. Request will be send into this queue. Body of request is especially defined to recongized type of request. Queue is designed to process multiple types of requests. Every request message contains:

* type of message,
* identificator of request in UUID,
* body od message (IDEA message),
* optional arguments.

Request can be send by this code:

    credentials = pika.PlainCredentials(’guest’, ’guest’)
    parameters = pika.ConnectionParameters(’localhost’,
                                           5672,
                                           ’/’,
                                           credentials)
    connection = pika.BlockingConnection(parameters)
    channel = connection.channel()
    channel.basic_publish(exchange=’celery’,
                          routing_key=’celery’,
                          body=’{"task": "add",
                                 "id": "’ + str(uuid.uuid4()) + ’",
                                 "args": [’ + json.dumps(idea) + ’],
                                 "kwargs": {}}’,
                          properties=pika.BasicProperties
                                     (content_type=’application/json’))
    connection.close()

Every message is tag by *content_type='application/json'* to be readable as JSON.


CELERY
------

Process of Celery application are started with Supervisor with command

    celery worker -A tasks --loglevel=INFO

which run 1 main process of Celery and 8 worker processes. Main process  Celery worker proces zpracovává jemu pridelené úlohy podle pravidel
sepsaných v souboru tasks.py. Aby jednotlivé worker procesy nezpracovávaly
10http://www.celeryproject.org/
38
7.4. Neo4j
stejné úlohy, používá Celery víceprocesové zpracování, který predá jednu úlohu
bezpecne pouze jednomu procesu.
Celery vyžaduje rešení, které mu bude predávat úlohy a které pak zpetne
prijme výsledky zpracování úloh. Takovým rešením je obecne message broker.
Celery podporuje príjem zpráv z více typu message brokers, byl vybrán
RabbitMQ.
V souboru tasks.py jsou definovány funkce, které budou zpracovávat príchozí
zprávy. Tyto funkce jsou oznaceny @app.task, to znamená, že jsou soucástí
Celery rešení. Celé oznacení vypadá následovne:
@app.task(serializer=’json’, name=’add’)
Funkce ctou zprávy ve formátu JSON. Každá funkce dostane jen zprávu
s oznacením dané funkce, tím je zajišteno, že funkce bude umet zpracovat
zprávu. Tento soubor importuje soubor celeries.py, který obsahuje definování
aplikace Celery, tedy název (pouze oznacení) a spojení s message broker
instancí vcetne spojení s message broker instancí pro vracení výsledku.
Celery aplikace byla spuštena následujícím príkazem:
app = Celery(’celery’,
backend=’amqp://localhost:5672’,
broker=’amqp://localhost:5672’)
app.start()