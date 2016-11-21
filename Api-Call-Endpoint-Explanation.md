## General Information
### Http Headers
All http request and response headers MUST have:
```
Content-type: application/json
```
Otherwise Error 400 is displayed

### Http Methods
Method Name | Case
---- | ----
GET | To fetch data from the database
POST | To add new data from the database
PATCH | To update existing data from the database
DELETE | To remove existing data from the database


### Http Response codes

The api responds with the following http codes:

RESPONSE CODE | Description
---- | -----
400 | It is returned when something wrong with the input data either on http body or from url parameters or wrong headers were provided
403 | When an action requires http authentication and wrong or no credentials provided
404 | When an endpoint does not exists or a Http Get action returns no data
405 | When you perform an Http Action to an endpoint that does not support it. eg. You perform http *POST* on an action that allow only http *GET*.
500 | General purpose error code. It covers any other case that is not covered above
202 | When a new entry is created from the database.
201 | When an entry is removed or modified from the database.
200 | For any other non errorous case that is not mentioned above.

## Endpoints
### Endoint `/weather`
#### GET
It fetches the forecast of a specified time period.
#### Authentication
Not Required
#### Parameters
All parameters are provided via url and are optional:

Parameter Name | Type & Format | Description
---- | ---- | ----
city_id* | INTEGER | The id of the city
city_name* | STRING that looks like ^City Name^, ^Country^ | The name and the country of the city
from_timestamp| Date in format YYYY-MM-DD HH:mm:ss as specified in moment.js | De day we want the weather
forecast_duration | UNSIGNED INTEGER | How many days the forecast should be displayed
From the table above only **one** parameter with `*` must be provided. If more that one provided a response with 400 status is returned. Also when you provide `forecast_duration` parameter also must provide `from_timestamp` parameter otherwise a response with 400 status is returned.
#### Examples
On the examples the **curl** program is used:
#### Example 1: Successfull api call without parameters

> GET /weather

Command:

```
curl -X GET -i http://localhost:8000/weather
```
Sample Response:

```
HTTP/1.1 200 OK
X-Powered-By: Express
Connection: close
content-type: application/json
Date: Mon, 21 Nov 2016 21:20:09 GMT
Content-Length: 420

[{"date":"2016-11-19","id":1,"temperature_max":12,"temperature_min":9,"name":"Athens","country":"Greece"},{"date":"2016-11-20","id":4,"temperature_max":-3,"temperature_min":2,"name":"Athens","country":"Greece"},{"date":"2016-11-21","id":5,"temperature_max":0,"temperature_min":4,"name":"Athens","country":"Greece"},{"date":"2016-11-22","id":2,"temperature_max":18,"temperature_min":3,"name":"Athens","country":"Greece"}]
```

#### Example 2: A successfull api call providing the forecast for 5 days of a specific city (using `city_id`):

> GET /weather?city_id=1&forecast_duration=5&from_timestamp=2016-11-19

Command
```
curl -X GET -i http://localhost:8000/weather?city_id=1&forecast_duration=5&from_timestamp=2016-11-19
```

Sample response
```
HTTP/1.1 200 OK
X-Powered-By: Express
Connection: close
content-type: application/json
Date: Mon, 21 Nov 2016 21:28:33 GMT
Content-Length: 420

[{"date":"2016-11-19","id":1,"temperature_max":12,"temperature_min":9,"name":"Athens","country":"Greece"},{"date":"2016-11-20","id":4,"temperature_max":-3,"temperature_min":2,"name":"Athens","country":"Greece"},{"date":"2016-11-21","id":5,"temperature_max":0,"temperature_min":4,"name":"Athens","country":"Greece"},{"date":"2016-11-22","id":2,"temperature_max":18,"temperature_min":3,"name":"Athens","country":"Greece"}]
```

#### Example 3: A successful api call providing the forecast for 5 days of a specific city (using `city_name`):

> GET /weather?city_name=Athens&forecast_duration=5&from_timestamp=2016-11-19

Command
```
curl -X GET -i http://localhost:8000/weather?city_name=Athens&forecast_duration=5&from_timestamp=2016-11-19
```

Sample response
```
HTTP/1.1 200 OK
X-Powered-By: Express
Connection: close
content-type: application/json
Date: Mon, 21 Nov 2016 21:28:33 GMT
Content-Length: 420

[{"date":"2016-11-19","id":1,"temperature_max":12,"temperature_min":9,"name":"Athens","country":"Greece"},{"date":"2016-11-20","id":4,"temperature_max":-3,"temperature_min":2,"name":"Athens","country":"Greece"},{"date":"2016-11-21","id":5,"temperature_max":0,"temperature_min":4,"name":"Athens","country":"Greece"},{"date":"2016-11-22","id":2,"temperature_max":18,"temperature_min":3,"name":"Athens","country":"Greece"}]
```

### Endpoint `/city`
#### GET
It fetches information regarding a city.
#### Authentication
Not Required
#### Parameters
All parameters are provided via url and are optional:

Parameter Name | Type & Format | Description
------ | ----- | -----
id | INTEGER | The id of a city
name | STRING that looks like ^City Name^, ^Country^ | The name and the country of the city
long | FLOAT | The longtitude GPS Coordinate
lat | FLOAT | The latitude GPS Coordinate

If parameters needed then it must be given like that:

URL | Description
----- | -------
/city?id=*value* | In order to get a city by its id
/city?name=*value* | In order to search for a city having this name
/city?lon=*longtitude*&lat=*latitude* | To search the closest city to the given coordinates
/city?name=*value*&lon=*longtitude*&lat=*latitude* | To search the closest city having name to the given coordinates

Any other case will return a response with status 400.

### Endpoint /city/favourites
#### GET
Retrieves all the user's favourite cities
#### Authentication
Basic http authentication required
#### Parameters
All parameters are provided via url and are optional:

Parameter Name | Type & Format | Description
------ | ----- | -----
page | UNSIGNED INTEGER | The page for result pagination
page_size | UNSIGNED INTEGER | How many results per page required

If only `page` parameter is provided then by befault 10 results will be returned, if only `page_size` parameter provided that the first page will be returned. The page count starts **from 1** and if on `page` parameter is given value 0 error 400 will be returned

#### Example
> GET /city/favourites?page=1&limit=20

Curl command:
```
curl -X GET --user hello:hello -i  'http://localhost:8000/city/favourites?page=1&limit=20'
```

Sample Response:
````
HTTP/1.1 200 OK
X-Powered-By: Express
Connection: close
content-type: application/json
Date: Mon, 21 Nov 2016 22:10:00 GMT
Content-Length: 88

[{"id":1,"name":"Athens","country":"Greece"},{"id":3,"name":"Lamia","country":"Greece"}]
````

#### POST
Inserts a city as a favorite.

#### Authentication
Basic http authentication required

#### Parameters
The parameter is provided via http body as a JSON.

Parameter Name | Type & Format | Description
------ | ----- | -----
city_id | INTEGER | The id of the city

All parameters are required. If not provided it will return error 400 (in case that correct user credentials were provided).

### Example
> POST /city/favourites

Command

```
curl -X POST -d'{"city_id":4}' -H "Content-type:application/json" --user hello:hello -i  http://localhost:8000/city/favourites
```

Sample response for success:

```
HTTP/1.1 201 Created
X-Powered-By: Express
content-type: application/json
Date: Mon, 21 Nov 2016 22:26:00 GMT
Connection: keep-alive
Content-Length: 44

{"message":"The entry sucessfully inserted"}
```

And if you resent id it will return

```
HTTP/1.1 500 Internal Server Error
X-Powered-By: Express
content-type: application/json
Date: Mon, 21 Nov 2016 22:27:17 GMT
Connection: keep-alive
Content-Length: 38

{"message":"The entry already exists"}
```

#### DELETE
Inserts a city as a favorite.

#### Authentication
Basic http authentication required

#### Parameters
The parameter is provided via http body as a JSON.

Parameter Name | Type & Format | Description
------ | ----- | -----
city_id | INTEGER | The id of the city

All parameters are required. If not provided it will return error 400 (in case that correct user credentials were provided).


### Example
> DELETE /city/favourites

Command

```
curl -X POST -d'{"city_id":4}' -H "Content-type:application/json" --user hello:hello -i  http://localhost:8000/city/favourites
```

Sample response for success:

```
HTTP/1.1 202 Accepted
X-Powered-By: Express
content-type: application/json
Date: Mon, 21 Nov 2016 22:28:58 GMT
Connection: keep-alive
Content-Length: 43

{"message":"The entry sucessfully deleted"}
```

And if you resent id it will return

```
HTTP/1.1 500 Internal Server Error
X-Powered-By: Express
content-type: application/json
Date: Mon, 21 Nov 2016 22:30:01 GMT
Connection: keep-alive
Content-Length: 51

{"message":"There it not such a city as favourite"}
```