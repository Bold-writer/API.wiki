
# API Documentation
## REST API
## Base URL
https://restful-api.dev/
## Endpoint
/objects
## End points summary

Method | Endpoint | Description
-- | -- | --
GET | /objects | List all objects
GET | /objects/{id} | Retrieve a specific object
POST | /objects | Create a new object
PUT | /objects{id} | Replace an object completely or Update
PATCH | /objects{id} | Update part of an object
DELETE | /objects{id} | Delete an objects

## GET /objects
### Description:
Returns a list of all stored objects.
* ![Screenshot 2025-04-13 165043](https://github.com/user-attachments/assets/6503edda-64b3-47d5-bbdd-450bb2b6768b)

### Success Response:
* Code: 200 OK
* Content-Type: application/json
* ![Screenshot 2025-04-13 165101](https://github.com/user-attachments/assets/35f04a24-dfab-4748-a539-05cc5efc0d1c)

* Eamaple:
 [
{
"id":"1",
"name":"Google Pixel 6 Pro",
"data":{
"color":"Cloudy White",
"capacity":"128 GB"
}
},
{
"id":"2",
"name":"Apple iPhone 12 Mini, 256GB, Blue","data":null
},
{
"id":"3",
"name":"Apple iPhone 12 Pro Max",
"data":{
"color":"Cloudy White",
"capacity GB":512
}
},
{"id":"4",
"name":"Apple iPhone 11,
64GB",
"data":{
"price":389.99,
"color":"Purple"
}
},
{
"id":"5",
"name":"Samsung Galaxy Z Fold2",
"data":{
"price":689.99,
"color":"Brown"
}
},
{
"id":"6",
"name":"Apple AirPods",
"data":{
"generation":"3rd",
"price":120
}
},
{
"id":"7",
"name":"Apple MacBook Pro 16",
"data":{
"year":2019,
"price":1849.99,
"CPU model":"Intel Core i9",
"Hard disk size":"1 TB"
}
},
{
"id":"8",
"name":"Apple Watch Series 8",
"data":
{
"Strap Colour":"Elderberry",
"Case Size":"41mm"
}
},
{
"id":"9",
"name":"Beats Studio3 Wireless",
"data":
{
"Color":"Red",
"Description":"High-performance wireless noise cancelling headphones"
}
},
{
"id":"10",
"name":"Apple iPad Mini 5th Gen",
"data":
{
"Capacity":"64 GB",
"Screen size":7.9
}
},
{
"id":"11",
"name":"Apple iPad Mini 5th Gen",
"data":
{
"Capacity":"254 GB",
"Screen size":7.9
}
},
{
"id":"12",
"name":"Apple iPad Air",
"data":
{
"Generation":"4th",
"Price":"419.99",
"Capacity":"64 GB"
}
},
{
"id":"13",
"name":"Apple iPad Air",
"data":
{
"Generation":"4th",
"Price":"519.99",
"Capacity":"256 GB"
}
}
]

##  GET /objects/{id}
### Description:
Returns a specific object using its id.
* ![Screenshot 2025-04-13 165548](https://github.com/user-attachments/assets/8e49f9c2-61bd-4430-a1fd-2f4408b71995)

### Success Response:
* Code: 200 OK.
* Content-Type: application/json.
* ![Screenshot 2025-04-13 165610](https://github.com/user-attachments/assets/d4fe21a5-4752-4ee5-a434-86ccf29f9403)


### Error Response:
* Code: 404 Not Found
* Message: Object not found
 

## POST /objects
###  Description:
Creates a new object. The object must include a name, and may include any arbitrary key-value pairs in data.

* Auth: Not Required
### Request Body:
* ![Screenshot 2025-04-13 170516](https://github.com/user-attachments/assets/8a60c4b0-56d2-4e5e-8834-d7a5d9920339)
###  Response
* ![Screenshot 2025-04-13 170557](https://github.com/user-attachments/assets/91d85e47-5d1c-40ce-8401-9825e804d9b4)

### Success Response:
* Code: 200 OK

## NOTE: PASTE THE ID NUMBER GEBERATED IN THE REST POST.FOR PUT,PATCH, DELETE.(Paste the id number in the HTTP Body, then click Run button and get Response date) 

##  PUT /objects/{id}
### Description:
Replaces the full object by ID. All fields are overwritten.

 ### Request Body:

* ![Screenshot 2025-04-13 171536](https://github.com/user-attachments/assets/b5e81485-0ae6-441d-bb05-1558c54c2391)

### Response
 
* ![Screenshot 2025-04-13 171941](https://github.com/user-attachments/assets/cb2559ad-2931-4ba3-ba11-2807c57fa0ef)

### Success Response:
Code: 200 OK
 ### Error Response:
Code: 404 Not Found
* ![Screenshot 2025-04-13 171706](https://github.com/user-attachments/assets/6898b5a7-3912-47ae-9f7e-d1c7a6fec939)


 ## PATCH /objects/{id}
### Description:
Partially updates the object by ID. Only fields provided in the body will be updated.
* ![Screenshot 2025-04-13 172401](https://github.com/user-attachments/assets/0baea6da-5e32-429e-a5cf-db290761070b)


### Request Body:
* ![Screenshot 2025-04-13 172611](https://github.com/user-attachments/assets/cfb85360-89da-4a88-85b3-0ebc26e3dc12)
### Response
* ![Screenshot 2025-04-13 172628](https://github.com/user-attachments/assets/aaaad283-f83e-4d8b-b601-1774c6faf69d)
### Error
* ![Screenshot 2025-04-13 172628](https://github.com/user-attachments/assets/01637d74-7411-4692-b906-f7380378dfd2)
 
## DELETE /objects/{id}
 ### Description:
Deletes the object by ID.
* ![Screenshot 2025-04-13 172957](https://github.com/user-attachments/assets/00b66a37-b026-4f0c-bd1b-993cb6b5a62b)

### Success Response:
* Code: 200 OK

### Response:
* ![Screenshot 2025-04-13 173014](https://github.com/user-attachments/assets/ff611af6-6d19-4de5-81cb-a46afe5d1fc1)


### Error:
Code: 404 Not Found


## Data Model


Field | Type | Required | Description
-- | -- | -- | --
id | string | No | Auto-generated unique identifier
name | string | Yes | Object name
data | object | No | Arbitrary key-value object data


***

## SOAP API
## Overview of the Calculator SOAP API
* Service Name: Calculator

* Namespace: http://tempuri.org/

## Endpoint:[http://www.dneonline.com/calculator.asmx?WSDL](http://www.dneonline.com/calculator.asmx?WSDL)
* Open Katalon Studio 
* Select and click on Import WSDL from File/Url option at the right side top.
* Import WSDl message display on the screen, enter the base.
* Select and click on Object Repository.
* ADD,SUB,DIVIDE,MULTIPLY,SUBTRACT available in the Object repository option.
* Click on ADD option, auto filled screen display ,select SOAP option at the right side of the test bar
* Click on Load Service Function and Load New Content
* Click Run.













































































































































