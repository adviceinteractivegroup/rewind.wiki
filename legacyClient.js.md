# legacyClient.js

## status:
_select count(status), status from aclients group by status;_
* **paused**: is a client with a canceled order. _*supported_
* **inactive**: is a client without orders yet. _*supported_
* **widget lead**: is a client created via the widget. _*supported_
* **active**: is a client with orders. _*supported_
* **Duplicate**: is a duplicate client. _*bug_
* **0**: TO DO. _*bug_
* **''**: TO DO. _*bug_
* **Deleted**: TO DO. _*bug_

## deleted:
_select count(deleted), deleted from aclients group by deleted;_
_this key has more priority that inactive key_
* **true**: is an active client. _*supported_
* **false**: is an inactive client. _*supported_

## inactive:
_select count(inactive), inactive from aclients group by inactive;_
* **0**: is an active client. _*supported_
* **1**: is an inactive client. _*supported_