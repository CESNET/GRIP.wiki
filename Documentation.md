DOCUMENTATION
=============

API
---

GRIP API is accessable only from localhost of GRIP. API is written in Flask web framework and deployed with WSGI module in Apache.

ROUTES
------

To find list of all found groups with reason for putting together:

	/grip/groups/list

To find groups, which contain given IP address:

	/grip/groups/<ip>

To find all IP addresses, which are part of given ID of group:

	/grip/group/<id>

Response is in format of list of found IDs of groups and reason to create the group or list of IP addresses in group. 

