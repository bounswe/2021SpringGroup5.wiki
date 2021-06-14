# weatherCondition API description - Author: Gözde Ünver
It returns the weather condition of the searched town with the data of the previous search.
Country, town, x and y coordinations, description of the weather, pressure, temperature, humidity, speed and angle of the wind is provided.
## For the API service functionality
### GET functionality
It returns an empty json with status code 200.

### POST functionality
When the user gives a json in this format:
```{ Town : town_name }```
it returns the weather condition of the town with the data of the previous search.

## For the UI of the API
### GET functionality
It returns a form to write a town name to get its weather condition.

### POST functionality
When the user has typed a town name, it returns the weather condition of the town with the data of the previous search as two lists.
If the current search is not appropriate, it says "Not valid town name" and if there is no previous search it says "No previous search"

## Functions
### def weather_api(request)

It returns json response for the get and post requests. If the request is a GET, then ```weather(method,searchTown=None)``` is called with the parameter request.method which is "GET" and not any town information is sent to the method ```weather(method,searchTown=None)``` since this is a GET request. <br>
If the request is POST, then ```weather(method,searchTown=None)``` is called with the parameter request.method which is "POST" and request.POST.get("Town") which is the given town name to search the weather condition.<br>
```weather(method,searchTown=None)``` returns json response for both type of requests and these responses are also returned by the ```def weather_api(request)``` function.

### def weather(method,searchTown=None)

method: Stores the type of the request<br>
searchTown: Stores the searched town name for POST requests. It is None if the request type is GET.<br>

For method==GET: <br>
Return value: ```Response({},status=status.HTTP_200_OK) ```<br>

For method==POST:<br>

Weather condition of a town is returned from openweathermap API via this URI:<br>
```http://api.openweathermap.org/data/2.5/weather?q={}&appid={}&units=metric``` <br>

Return value:
Data of the previous search is also provided. If openweathermap API returns with status code 200, the validity of the data is
checked. If the data fits the limits of the model (If the length of the town and country names are less than or equal to 15 and the length of description is less than or equal to 50) then the data is saved in the database, the previous one and new weather conditions are
returned with the status code 201. If the data doesn't fit the limits of the model, then only the previous data ise sent with the status code 400. <br>

### def showWeather(request)

It renders the data in the response returned by the ```weather(method,searchTown=None)``` function with html files. For get requests an html page where the user can type the name of town shows up, for post requests a view page where the weather conditions of the current and the previous page are listed is shown.

### API key
It can be found in the .env file of the group5_api folder.<br>

## Example API requests and responses

Get Request:<br>
```None``` given<br>

Response:<br>
```{}```<br>

Status code: 200<br>

Post Request 1: <br>
```{“Town” : “London”}```<br>
Response:<br>
```{
    "new": {
        "country": "GB",
        "town": "London",
        "x": 51.5085,
        "y": -0.1257,
        "description": "broken clouds",
        "degrees": 24.12,
        "pressure": 1023,
        "humidity": 49,
        "speed": 3.02,
        "degreeOfWind": 248
    },
    "old": {
        "id": 1,
        "country": "TR",
        "town": "Istanbul",
        "x": 41.0351,
        "y": 28.9833,
        "description": "clear sky",
        "degrees": 22.28,
        "pressure": 1016.0,
        "humidity": 53.0,
        "speed": 1.71,
        "degreeOfWind": 162.0
    }
}
```
Status code: 201<br>

Post Request 2: <br>
```{"Town" : "shoe" }```<br>
Response:<br>
```{
    "new": {},
    "old": {
        "id": 1,
        "country": "TR",
        "town": "Istanbul",
        "x": 41.0351,
        "y": 28.9833,
        "description": "clear sky",
        "degrees": 22.28,
        "pressure": 1016.0,
        "humidity": 53.0,
        "speed": 1.71,
        "degreeOfWind": 162.0
    }
}
```
Status Code: 404<br>

Post Request 3:<br>
```{"Town" : "llanfairpwllgwyngyllgogerychwyrndrobwllllantysiliogogogoch"}```
Response:<br>
```{
    "new": {},
    "old": {
        "id": 1,
        "country": "TR",
        "town": "Istanbul",
        "x": 41.0351,
        "y": 28.9833,
        "description": "clear sky",
        "degrees": 22.28,
        "pressure": 1016.0,
        "humidity": 53.0,
        "speed": 1.71,
        "degreeOfWind": 162.0
    }
}
```
Status Code: 400
## Example UI images of the API
1. Type a town name
![res](https://user-images.githubusercontent.com/56361766/121249127-e82b1600-c8ac-11eb-92f4-50042df7b641.jpg)
2. The result of the current search and the previous search(if there is) is provided.
![tmp](https://user-images.githubusercontent.com/56361766/121251277-5cff4f80-c8af-11eb-9863-156ddace5b9f.jpg)



# exchangeRateAPI - API Documentation - Author: Umut Gün


**1. POST /add/category/**

Creating a new sport category into database

**Parameters:**

*category\_name:* String the name of the category

*category\_description:* String the description of the category

*max\_player:* Integer max player can play that category

**Response:**

Response in JSON. With the following information:

*responseCode:* The status code of the response

*responseText:* The status message of the response


**2. GET /category/ or /category/all/**

Returns all categories which saved into database

**Response:**

Response in JSON. With the following information:

*category\_name:* String the name of the category

*category\_description:* String the description of the category

*max\_player:* Integer max player can play that category


**3. GET /category/&lt;str:category\_name&gt;/**

Returns spesifik category fields by category name

**Parameters:**

*category\_name:* String the name of the category

**Response:**

Response in JSON. With the following information:

*category\_name*

*category\_description*

*max\_player*


**4. POST /add/eventPost/**

Creating a event post into database

**Parameters:**

*event\_post\_id:* Integer event post id which can be added manually or
incrementally

*date\_time:* Datetime date of the event

*participation\_limit:* Integer limit of the participation

*spectator\_limi:* Integer limit of the spectator

*rule:* String the rule of event which determined by creator

*equipment\_requirement:* String event creator can determine equipment
requirements for that event

*status: String the status of the event like online, face-to-face*

*location: String the location of the event, it can be address or
choosing from the map*

*contact\_info: String the information of the creator of event*

*skill\_requirement: String event creator can determine skill
requirements of the participation*

*repating\_frequency: Integer event creator can create event
automatically for next weeks while using that field*

**Response:**

Response in JSON. With the following information:

*responseCode:* The status code of the response

*responseText:* The status message of the response


**5. GET /eventPost/ or /eventPost/all/**

Returns all event posts which saved into database

**Response:**

Response in JSON. With the following information:

*event\_post\_id*

*date\_time*

*participation\_limit*

*spectator\_limit*

*rule*

*equipment\_requirement*

*status*

*location*

*contact\_info*

*skill\_requirement*

*repating\_frequency*


**6. GET /eventPost/&lt;int:post\_id&gt;/**

Returns spesifik event post fields by event post id

**Parameters:**

*event\_post\_id:* Integer event post id

**Response:**

Response in JSON. With the following information:

*event\_post\_id*

*date\_time*

*participation\_limit*

*spectator\_limit*

*rule*

*equipment\_requirement*

*status*

*location*

*contact\_info*

*skill\_requirement*

*repating\_frequency*


**7. GET /currency/ or /currency/all/**

Returns all currencies rates from external API which is
http://openexchangerates.org/

**Response:**

Response in JSON. With the following information:

*disclaimer: String the term link*

*licence: String the licence link*

*timestamp: Timestamp the response time for API*

*base: String the base currency which is USD*

*rates Array it returns all currency rates based on USD*


***8*. GET /currency/&lt;str:target\_currency&gt;/**

Returns spesifik a currency rate from external API

**Parameters:**

*target\_currency:* String the target currency which learned exchange
rate based on USD

**Response:**

Response in TEXT. With the following information:

*responseCode:* The status code of the response

*responseText:* The status message of the response


**9. POST /add/currentCurrency/**

Calculates any amount of USD to target exchange rate and add inputs and
result into database

**Parameters:**

*base\_total:* Integer total amount of currency to exchange another rate

*target\_currency:* String the target currency which exchange to it

**Response:**

Response in JSON. With the following information:

*responseCode:* The status code of the response

*responseText:* The status message of the response (if successful, the
calculation is shown here)

