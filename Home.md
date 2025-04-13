# API Documentation
## Base URL
https://api.restful-api.dev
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
> Description:
Returns a list of all stored objects.

Success Response:
* Code: 200 OK
* Content-Type: application/json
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
> Description:
Returns a specific object using its id.

Success Response:
* Code: 200 OK.
* Content-Type: application/json.

Error Response:
* Code: 404 Not Found
* Message: Object not found

## POST /objects
> Description:
Creates a new object. The object must include a name, and may include any arbitrary key-value pairs in data.

* Auth: Not Required

Request Body:
{
  "name": "Test Device",
  "data": {
    "brand": "ExampleCo",
    "specs": "Spec details here"
  }
}
 > Success Response:
* Code: 200 OK

##  PUT /objects/{id}
>  Description:
Replaces the full object by ID. All fields are overwritten.

 Request Body:

{
  "name": "Updated Device",
  "data": {
    "brand": "UpdatedCo"
  }
}
 Success Response:
Code: 200 OK
 Error Response:
Code: 404 Not Found

 ## PATCH /objects/{id}
➤ Description:
Partially updates the object by ID. Only fields provided in the body will be updated.

Request Body:
{
  "name": "Partially Updated Device"
}

## DELETE /objects/{id}
> Description:
Deletes the object by ID.

Success Response:
* Code: 200 OK

Response:{
  "message": "Object deleted successfully"
}
Error:
Code: 404 Not Found

## Data Model


Field | Type | Required | Description
-- | -- | -- | --
id | string | No | Auto-generated unique identifier
name | string | Yes | Object name
data | object | No | Arbitrary key-value object data















































































































































