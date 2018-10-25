ARCHITECTURE AND IMPLEMENTATION
===============================

ARCHITECTURE
------------

GRIP system was designed as central modul with internal storage and part for comunication with other systems. See picture 1.
![Pic. 1: Design](https://github.com/CESNET/GRIP/blob/master/doc/navrh_en.png)

The GRIP system was especially designed to handle multiple requests with different durations at a time, and quickly accessed the database of linked records. In the picture you see system architecture. The system consists of a queue of requests, there was used message broker RabbitMQ, backend that handles requests by using Celery, frontend with a web framework Python Flask for creating REST API, and graph database Neo4j. See picture 2.

![Pic. 2: Architecture](https://github.com/CESNET/GRIP/blob/master/doc/architektura.png)

System was designed for connecting multiple source of data. The Warden system is currently the only source of data, in future we connect other systems and modules.

System uses multitreading and queue of requests. This ensure the handling of multiple requests at same time and with different duration of processing, also the handling of multiple query from multiple source and the handling requests from multiple sources. 

The core of system (**backend**) contains Celery service. Celery is task manager - it makes tasks from requests and it processing the tasks. Celery is connected to message broker, so it imidietly knows there is a new task.

System uses REST API (**frontend**) to send information about result - response with found group/IP addresses.


IMPLEMENTATION
--------------

The diagram of all components is shown in picture 3. 

![Pic. 3: Diagram of components](https://github.com/CESNET/GRIP/blob/master/doc/all.png)

### Supervisor

Supervisor is UNIX client/server software. It controls processes which it starts. In our case it starts Python script which starts application of Celery and it create 8 workers for Celery. It ensure the Celery application will start even after restart of server.


### RabbitMQ

RabbitMQ is message broker, it holds queue of requests. All (even future) source of data send a ADD request into queue and Celery application turn that request into task and give it to its non-working worker to process. RabbitMQ holds that queue, so if there is more requests than non-working worker, then requests can wait in queue. 

RabbitMQ accept request in special format. Every request contain
 - type of request tag
 - UUID of request
 - content of request (message)
 - arguments (usualy empty)


### Celery

Celery is distributed task queue, it handles tasks in real time. Tasks are processed by one or multiple processes - workers. 

Celery application is running as Supervisor process. 

Celery can process multiple type of requests. For every type of request it has function which handle request and process request according to its type. 


### PostgreSQL

PostgreSQL database was added because of faster processing of result groups. Database is just for internal purpose and do not store result groups.


### Neo4j

Neo4j is graph database. In our solution it makes connected storage of data made of nodes Ip, Note and Group. Database store result groups.


### Flask

Flask is web framework in Python. It creates REST API which is used to find results of system processing. API accepts 3 types of HTTP request:
 - request to show list of found groups,
 - request to show list of groups which given IP is part of,
 - request to show list of IP addresses of given group.

 Flask is running with WSGI application. 

