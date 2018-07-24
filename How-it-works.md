HOW IT WORKS
============

ADD TASK
--------

The process of adding a record requires a queue, a worker and a database to store record. Picture 5 shows the scheme for adding a record. 

In first step the request to add a security event record comes. This request comes from Warden or other source. Request is inserted into the RabbitMQ service into exchange *celery* with routing key *celery*. It is labeled with the UUID, **add** type of request and its message is readable in the JSON format. The message is a record of events in the format IDEA, so the message must be slightly modified to be later legible for the Neo4j graph database. The *createNode* function that transforms messages, is in the tasks.py file. The graph database can not insert the dictionary data type as the value of the key node, so all the values ​​with list of dictionaries type are rewritten. An example of an attribute transformation is given below. Attribute *Source*:

    "Source": [
        {
        "Type": ["Phishing"],
        "IP4": ["192.168.0.2-192.168.0.5", "192.168.0.10/25"]
        }
    ]

was rewritten into two attributes:

    "Source_Type": ["Phishing"],
    "Source_IP4": ["192.168.0.2-192.168.0.5", "192.168.0.10/25"]

RabbitMQ sends a request using the routing key to the correct queue *celery*. Here the request is waiting until someone picks up.

The Celery service is attached to the celery queue, when in queue appears any message, it take it and give it to one of the free work processes - workers. The working process works with `tasks.py`, `celeries.py`, `grouping.py` and `listIps.py`. In the `tasks.py` file, it selects a function labeled as a function for message processing, Celery worker selects one whose name is the same as the type of request in RabbitMQ - **add**. Performs an add function to check if the message contains all mandatory attributes and sells a list of IP addresses that are in the *Source* attribute to Neo4j graphs. This creates a group of IP addresses, which are in one event and therefore logically related. In addition it starts a function which looks for similarities in records and IP addresses in time (more about the algorithm in section Algorithm). The result re-sends to the Neo4j database.

The last step in the schema is the work of graph databases Neo4j. Function, which add or modify data in the database, are in the `tasks.py` file. The algorithm searches the database for the existing IP addresses. If the IP address exists in the database, another event is added to it or have merged with other IP addresses. If the IP address does not exist in the database,
adds a new Ip node, adds an event and joins it to correct groups. 

This is the process of adding the recording. There is no need to send a response to the system,
which sent the request. If the GRIP system is not completed successfully, system GRIP could accept additional requirements that have already been processed and could have been somehow connected to an unsuccessfully processed request. Waiting for successful completion would slow down the whole process.

FIND TASK
---------

DELETE OLD TASKS
----------------