# API
The following is a doc for using our backend API.
## Users
`route: /api/users/`

| HTTP Requests 	| Description of Action 	| Response (JSON)                	|
|:-------------:	|-----------------------	|--------------------------------	|
| POST          	| Creates a new user.   	| success, status, message       	|
| DELETE        	| Deletes all users.    	| success, status, message       	|
| GET           	| Get all users.        	| success, status, message, users	|

`route: /api/users/12345`

| HTTP Requests 	| Description of Action 	| Response (JSON)                	|
|:-------------:	|-----------------------	|--------------------------------	|
| PUT           	| Updates user.          	| success, status, message       	|
| DELETE        	| Deletes user.         	| success, status, message       	|
| GET           	| Get user information.        	| success, status, message, user 	| 

