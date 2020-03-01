## Server-side API Routes:

### Location:

`PATH` 

### GET `/api/v1/foods/:month`  

- Calls `getInSeasonFoods` db function  
- The `getInSeason(months)` function gets joins food and price tables and returns an object with the following response structure: 

```js
{
  [
    {
      "id": 1,
      "name": "Apple",
      "reoName": "",
      "price": 2.5,
      "image": "/PATH",
      "nzGrown": true,
      "lastMonth": 12,
      "firstMonth": 1
      
    }
  ]
}
```

#### Error Handling 

The following error response(s) are sent:
* database connection errors - status 500 response and message "We had a problem getting in season foods. You can try refreshing the page"
* month not found in DB - status 404 response.
* If you're having a great day - status 200 response.

### GET `api/v1/food/:id`  

-- Calls db function `getFoodDetails'
-- The getInSeason(months) function gets joins food and price tables and returns an object with the following response structure:

```js
{
 "id": 1
 "name":Apple,
 "reoName": "",
 "price": 2.5,
 "image": "/PATH",
 "nzGrown": true,
 "lastMonth": 12,
 "firstMonth": 1
 "details": 'is good'
}
```

#### Error Handling 

The following error response(s) are sent:
* database connection errors - status 500 response.
* ID not found in DB - status 404 response.
* If you're having a great day - status 200 response.

# BELOW IS JUST EXAMPLE TEXT TO REPLACE!


### POST `/api/v1/foods`

- Expects a JSON object in `req.body`, sends new food as JSON object to client as response.
- The `addFood` function inserts the new food and returns the ID of the new food. 
- The `addFood` function calls the `addCarbonOutput` and `addWaterUsage` functions to insert the carbon outputs and water usages.

#### Request body:

```json
{
    "name": "Beef",
    "categoryId": 5,
    "carbonOutput": 0.2,
    "waterUsage": 5000

}
```

#### Response Example:

```json
{
    "id": 2,
    "name": "Beef",
    "categoryId": 5,
    "carbonOutput": 0.2,
    "waterUsage": 5000
}
```

#### Error Handling 

The following error response(s) are sent:
* database connection errors - status 500 response.
* ID not found in DB - status 404 response.
* If you're having a great day - status 200 response.

### PUT `/api/v1/foods/:id`

Calls the db function `editFood` and creates a new resource, then returns the edited food as a JSON object. 

:bug: If there is an error, it will send a status 500 with a message 'INTERNAL SERVER ERROR' + err.message.

:racehorse: If there is no error, the edited name will be added to the relevant food object in the database, as well as, it will res.json the relevant food object to the client.

Request body: 
```json
{
    "id": 2,
    "name": "Beef"
}
```

Response:
```json
{
    "id": 2,
    "name": "Beef",
    "categoryId": 2
}
```

### GET `/api/v1/foods/category/:categoryId`

Calls db function `getFoodsByCategory` and returns the list of foods filtered by the given `categoryId`

Response:
```json
[
  { "id": 1, "name": "banana", "categoryId": 2 },
  { "id": 2, "name": "orange", "categoryId": 2 },
  { "id": 3, "name": "tangelo", "categoryId": 2 },
  { "id": 4, "name": "broccoli", "categoryId": 2 }
]
```
