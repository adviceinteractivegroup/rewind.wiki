# client.js

## status: _select count(status), status from aclients group by status;_
* **paused**: is a client with a canceled order. _*supported_
* **inactive**: is a client without orders yet. _*supported_
* **widget lead**: is a client created via the widget. _*supported_
* **active**: is a client with orders. _*supported_
* **Duplicate**: is a duplicate client. _*bug_
* **0**: TO DO. _*bug_
* **''**: TO DO. _*bug_
* **Deleted**: TO DO. _*bug_