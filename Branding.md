The following is a doc for Branding .

![](https://i.imgur.com/h0tOZvu.png)

| HTTP Requests 	| Description of Action  | Expected Data from Front-End	| Response (JSON)                	|
|:-------------:	|----------------------- |------------------------------|--------------------------------	|
| POST          	| Creates a new user.    | fname, lname, email, password, engineer, display_image  | success, status, message       	|
| DELETE        	| Deletes all users.     | None	                        | success, status, message       	|
| GET           	| Get all users.         | None	                        | success, status, message, users	|
