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

## google_category_id:
_select count(google_category_id) from aclients where google_category_id!='';_
* **''**: 2583971. _*bug_

## name (d1):
_select count(d1) from aclients where d1='' and deleted='false' and inactive = 0 and status = 'Active';_
* **''**: 993. _*bug_

## address (d3):
_select count(d3) from aclients where d3='' and deleted='false' and inactive = 0 and status = 'Active';_
* **''**: 27. _*bug_

## phone (d7):
_select count(d7) from aclients where d7='' and deleted='false' and inactive = 0 and status = 'Active';_
* **''**: 349. _*bug_

## city (d4):
_select count(d4) from aclients where d4='' and deleted='false' and inactive = 0 and status = 'Active';_
* **''**: 510. _*bug_
* WE don't have a standard to save address.
https://github.com/adviceinteractivegroup/npm-package-util/blob/master/lib/address.js

## state (d5):
_select count(d5) from aclients where d5='' and deleted='false' and inactive = 0 and status = 'Active';_
* **''**: 1099. _*bug_

## zipcode (d6):
_select count(d6) from aclients where d6='' and deleted='false' and inactive = 0 and status = 'Active';_
* **''**: 1099. _*bug_

## website (d9):
_select count(d9) from aclients where d9='' and deleted='false' and inactive = 0 and status = 'Active';_
* **''**: 9463.

## email (d10):
_select count(d10) from aclients where d10='' and deleted='false' and inactive = 0 and status = 'Active';_
* **''**: 33408.
