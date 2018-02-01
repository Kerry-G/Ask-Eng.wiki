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

`route: /api/users/authenticate/`

| HTTP Requests 	| Description of Action 	| Response (JSON)                	|
|:-------------:	|-----------------------	|--------------------------------	|
| GET           	| Authenticate user.        	| success, status, message, user 	|
 
A user object might look something like:

```{"id":100, "fname": 'Jon', "lname": 'Mongeau', "email":'jon@jonmongeau.com', "password_hash":'PASSWORD_HASH_HERE', "register_date": '2017-30-01', "engineer": 'software', "display_image": '/path/to/img/1.jpg', "verified": 1 , "ups":0, "downs":0}```

A users object might look something like:

```[ <user_object> , <user2_object> , <user3_object> , ... ]```