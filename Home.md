# Documentation

***

## SIGNUP 
API route : http://localhost:3000/signup

method : POST

parameters : 


| key  | datatype | description |
| ------------- | ------------- | ------------- |
| name| String  | name of user | 
| email  | String | email of the user | 
| password| String | password of the user |
| age| number | age of the user |
| phone | number| unique mobile number of user |
| periodStart| String | period start date |
| periodEnd| String | period end date | 

Request Body : 

`{
    "email": "v@v12.com",
    "password" : "12",
    "age" : 23,
    "phone" : 4334343433,
    "periodStart" : "11/11/2023",
    "periodEnd": "11/13/2023",
    "name" : "V11"
}`

Response Body : 

`Signup successful`

***

## LOGIN 
API route : http://localhost:3000/login

method : POST

parameters : 


| key  | datatype | description |
| ------------- | ------------- | ------------- |
| email  | String | email of the user | 
| password| String | password of the user |


Request Body : 

`{
    "email": "v@v12.com",
    "password" : "12"
}`

Response Body : 

`login successful`

***




