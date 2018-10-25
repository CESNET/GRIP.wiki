HOW IT WORKS
============

Scheme of GRIP work:
![Pic. 1: Scheme of GRIP](https://github.com/CESNET/GRIP/blob/master/doc/scheme.png)

ADD TASK
--------

The process of adding a record requires a queue, a worker and a database to store record. Picture 5 shows the scheme for adding a record. 

In first step the request to add a security event record comes. This request comes from Warden or other source. Request is inserted into the RabbitMQ service into exchange *celery* with routing key *celery*. It is labeled with the UUID, **add** type of request and its message is readable in the JSON format. The message is a record of events in the format IDEA, so the message must be slightly modified to be later legible for the Neo4j graph database. The *create_node* function that transforms messages, is in the `create_node_from_idea.py` file. The graph database can not insert the dictionary data type as the value of the key node, so all the values ​​with list of dictionaries type are rewritten. An example of an attribute transformation is given below. Attribute *Source*:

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

The Celery service is attached to the celery queue, when in queue appears any message, it take it and give it to one of the free work processes - workers. The working process works with `tasks.py`, `celery_app.py`, `neo4j_db.py`, with scripts for importing into PostgreSQL database `import_history.py`, `import_main.py` and `import_uniq_ip.py`, with scripts for grouping `grouping_once.py`, `grouping_port_23.py` and `grouping_real_time.py` and with helping scripts `create_node_from_idea.py` and `list_ip_addr.py`. 

In the `tasks.py` file, it selects a function labeled as a function for message processing, Celery worker selects one whose name is the same as the type of request in RabbitMQ - **add**. Performs an add function. It check if the message contains all mandatory attributes, than it gets all source address from message. 

Next step is to import message into PostgreSQL tables - with importing scripts `import_history.py`, `import_main.py` and `import_uniq_ip.py`. This is made because of faster processing of data. In tables message is appropriately divided into columns, so the lines are fast to read and each tables is design for searching another type of group.

After importing there is a grouping stage. Application use only script `grouping_real_time.py`, other scripts `grouping_once.py` and `grouping_port_23.py` are use once in a time by crontab. Function search in tables by its own rules which looks for similarities in records and IP addresses in time and return found group/s.

The last step in the schema is the work of graph databases Neo4j. Function, which add or modify data in the database, are in the `neo4j_db.py` file. The algorithm searches the database for the existing IP addresses. If the IP address exists in the database, another event is added to it or have merged with other IP addresses. If the IP address does not exist in the database, adds a new Ip node, adds an event and joins it to correct groups. 

This is the process of adding the recording. There is no need to send a response to the system,
which sent the request. If the GRIP system is not completed successfully, system GRIP could accept additional requirements that have already been processed and could have been somehow connected to an unsuccessfully processed request. Waiting for successful completion would slow down the whole process.


FIND TASK
---------

The processes of finding an IP address or group are performed by the same principle over the REST API. The diagram of this solution is in Figure 7.5. The advantage of this solution is the ease of execution of the request. 

The request in this case comes from the localhost - the NERD system. 

The Apache web server detects that the request is sent to the endpoint of the GRIP system. According to `wsgi.py`, it is redirected to the `web.py` file where it finds endpoint definitions. Starts a feature for a given endpoint. 

The function calls Neo4j to find the desired entities. The database returns the result in the Python dictionary. The result of the JSON format is returned as a *Response* object with the header *content_type = 'application/json'* - the answer is readable as JSON format. 

If during testing it turns out that multi-threaded processing to handle NERD requests is not enough, a *processes=n* attribute can be added to the flask definition, where *n* is a number greater than 1. This causes multiple application processes to run. 

The GRIP system is ready to use the solution using the RabbitMQ queue. The difference is that the request is labeled as **find_ip** or **find_group** in the queue depending on whether it is searching for a list of groups according to the specified IP address or a list of IP addresses according to the specified group. The database searches for entities and returns the result of the Celery to worker, which puts it in the back queue set in the Celery. For each returned result, a new queue is created with the same name as the request ID, so the sender of the request will always find the correct answer to your request. The queue will be erased after a certain time. This solution has the advantage that requests can wait in the queue when the server loads.


DELETE OLD TASKS
----------------

Records are erased every 14 days. Therefore, it makes sense to have the scheduler called by cron.

A record is defined in the cron table, which determines the execution of the script every even week. The script sends the request to the queue the same as when sending a request to add a record. This request will be marked as an **update**.

The request through the Celery worker process gets to the Neo4j database, where deleting old records wil be executed. The schema of the data deletion algorithm is in scheme 7.6. The database returns no result.


ALGORITHM OF GROUPING
---------------------

At the beginning, the algorithm detects whether the record contains one of the ignored categories. It was decided to ignore the following categories:

* *Availability.Sabotage*
* *Availability.Outage*
* *Other*
* *Suspicious.TOR*
* *Vulnerable*

At the same time, the algorithm detects whether the record contains a minimum number of attributes. The following attributes are considered as minimum attributes:

* Source
* Target
* Category
* Description
* EventTime
* CeaseTime
* DetectTime
* Node

If the record does not contain these attributes, it is ignored because it does not contain enough information to basic record distinguish.

If the record contains all the necessary attributes and appropriate categories, it will go into the next phase of the algorithm - importing into PostgreSQL and grouping. 

After importing into PostgreSQL database the algorithm will then go to the grouping section and starts with first rule where it scans the records of the same category, same target ports and same target addresses and finds out if any other record does not match the currently checked record - it searches for the ideal match. 

Next part of the algorithm is divided into smaller cases. These cases are implemented for different categories. Records of different categories are thus processed in a different way, which will ensure more accurate results. 

The algorithm allows you to view the similarity of records for the different categories of records. This is a pair of categories that make sense to look for their context. A typical example is the combination of *Recon.Scanning* and *Attemp.Login*, when the attacker first scans the network, looking for vulnerabilities. Then they try to log in to the system using the vulnerability found. 

A similar combination of categories that can be related is the pair of *Recon.Scanning* and *Attempt.Exploit* when the attacker scans the network and looks for vulnerabilities that they will then try to use for malicious activity. *Attempt.Exploit* often marks an attempt to control the system or install unwanted software. 

The other two are *Recon.Scanning* and *Intrusion.Botnet*. This sequence of events indicates that the attacker first scanned the network and looked for vulnerabilities, found vulnerabilities, used it, and successfully compromised the system, in which case the system became part of the botnet. 

These pairs are checked for the existence of at least one IP address in *Target* attributes. 

The algorithm then continnues to search for similarities in history messages. 

By dividing the algorithm into smaller parts, it may happen for some categories of records that they will result in several groups for different reasons. The algorithm returns all groups. The algorithm at the end returns a dictionary field where each dictionary represents one group. Each group contains an IP address field and the reason these IP addresses have been merged. The resulting field is the entry to a function adding a record to the Neo4j database.
