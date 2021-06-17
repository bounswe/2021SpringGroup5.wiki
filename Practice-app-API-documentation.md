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


# Sport Relation API description - Author: Muhammed Furkan Atasoy
## Introduction

Sport Relation API is an API to learn similarities between different sports and get a suggestion from API. 

API is developed with Django Framework, and it uses PostgreSQL DBMS. Also, It uses [Decathlon API](https://developers.decathlon.com/products/sports/docs).

There are three capabilities of API. 

1. You can fetch a detailed sport information with a sport `pk`
2. You can learn top 5 similar sports to a sport by giving a sport `pk`
3. You can get a suggestion from API to learn which sport is the most relevant sport for you by giving three sports you interested in.

API has a user interface which developed with help of html templates rendering by Django. You can interact with API with help of UI.

### Sport Detail

**Endpoint:** `GET /sportRelation/api/sports/:pk`

This endpoint retrieves a single sport. The pk parameter is a unique primary key for a sport. 

**Request Parameters**

The only accepted (and required) parameter for this endpoint is the sport `pk`

**Example for :** `GET /sportRelation/api/sports/1`

```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 1,
    "name": "Duathlon",
    "description": "Because running and cycling are two perfectly complementary sports, duathlon will make you work on different muscles while putting forward your endurance abilities. Duathlon is a recreational and competitive solo or relay race, involving three segments: running, biking and running again. Will you have enough energy in your legs for the last portion?",
    "link": "/sports/1",
    "slug": "duathlon",
    "icon": null
}
```

### Similar Sport

**Endpoint:** `GET /sportRelation/api/similar/:pk` 

This endpoint retrieves at most five sports which are most similar sports with given sport in order. The pk parameter is a unique primary key for a sport. 

**Request Parameters**

The only accepted (and required) parameter for this endpoint is the sport `pk`

**Example for :** `GET /sportRelation/api/similar/1`

```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 391,
        "name": "Triathlon",
        "description": "Combining three endurance races, in order, swimming, cycling and running, triathlon is practiced over various distances, includes various derivatives (cross triathlon, winter triathlon, etc.) and allows you to take part in competitions alone or in teams. It is an ideal sport to build up your whole body without ever getting bored. Because three sports are better than one!",
        "link": "/sports/391",
        "slug": "triathlon",
        "icon": "https://sports-api-production.s3.amazonaws.com/uploads/sport/icon/391/449.svg",
        "weight": 0.360548345171094
    },
    {
        "id": 900,
        "name": "Aquathlon",
        "description": "Running and swimming are the center of your sporting life? Why don’t you take part in an aquathlon race? This individual recreative or competitive two-stage race includes a swimming portion followed by a running portion. This is a perfect balance to shape your legs and your arms!",
        "link": "/sports/900",
        "slug": "aquathlon",
        "icon": null,
        "weight": 0.25225590317391
    },
    {
        "id": 899,
        "name": "Winter triathlon",
        "description": null,
        "link": "/sports/899",
        "slug": "winter-triathlon",
        "icon": null,
        "weight": 0.238386339769658
    },
    {
        "id": 511,
        "name": "Long-distance running",
        "description": null,
        "link": "/sports/511",
        "slug": "long-distance-running",
        "icon": null,
        "weight": 0.215339218561191
    },
    {
        "id": 508,
        "name": "Adventure running",
        "description": null,
        "link": "/sports/508",
        "slug": "adventure-running",
        "icon": null,
        "weight": 0.215339218561191
    }
]
```

### Suggest Sport

**Endpoint:** `GET /sportRelation/api/suggest/:pk1-pk2-pk3`

This endpoint retrieves a single sport which are the suggestion of the system (sport which has maximum total weight) for given three sport. The pk1-pk2-pk3 parameter is a string which contains three unique primary keys for three sports. 

**Request Parameters**

The only accepted (and required) parameter for this endpoint is the  `pk1-pk2-pk3`

**Example for :** `GET /sportRelation/api/suggest/1-4-5`

```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 511,
    "name": "Long-distance running",
    "description": null,
    "link": "/sports/511",
    "slug": "long-distance-running",
    "icon": null,
    "weight": 0.790303418869382
}
```

### Save Sport List Script

**Endpoint:**  `POST /sportRelation/api/save-sport-list-script`

This endpoint saves necessary fields of all sports which retrieved from Decathlon API in order to fill database for future usages. It can only be called by super admin. 

**Example for :** `POST /sportRelation/api/save-sport-list-script` with basic authentication as a super admin

```json
HTTP 201 Created
Allow: POST, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "AcceptedIds": [
        282,
        284,
        285,
        224,
        286,
	...
		]
}
```



# dailyQuote API description - Author: Zuhal Didem Aytaç

Welcome to the Daily Quote API!

The Daily Quote API is an API that provides you daily quotes about sports, in English.  It uses the Quotes Rest API (https://quotes.rest/) as the remote API. The remote API provides a different quote for each date (quote of the day functionality).  The Daily Quote API filters the quote category as sports and the quote language as English by making a get request to a remote API (see section 1.1)

The Daily Quote API is written in Django and is connected with a PostgreSQL database. The Daily Quote API is a RESTful API.

Each day's quote, author and date are saved to the database if it has not been saved before. The Daily Quote API adds a rating functionality to the remote API. It supports GET and POST methods. When a user makes a GET request to the API, they see the average rating of the quote and the number of ratings made so far, along with the quote and the author. Users can rate the quote with a point of their wish. Allowed points are 0,1,2,3,4 and 5. When a POST request is made with a valid point, the total points of the quote is incremented by the given point and the total ratings of the quote is incremented by one. These values are updated in the database. Then, the new average value and number of ratings are returned in the response.

## Endpoint

`
GET http://localhost:8000/dailyQuote/api
`

This endpoint retrieves the sports quote of today, it’s author, the average of ratings and the number of ratings of that quote.

### Request Parameters

None

### Response

`
Response({"response": <dictionary>}, status=<HTTP status>)
`

### Example Response
```
{
    "response":
        "quote_text": "Bodybuilding is much like any other sport. To be successful, you must dedicate yourself 100% to your training, diet and mental approach.",
        "author": "Arnold Schwarzenegger",
        "value": "5.0",
        "ratings": 1
    }
}
```
This is a successful response with status code 200.

<br><br>

## Endpoint

`POST http://localhost:8000/dailyQuote/api/`


This endpoint allows rating the quote between 0 and 5. The response is the quote of, it’s author, the new average of ratings and the new number of ratings of that quote.

### Request Parameters

Points: Taken as form parameter. Stands for the points the user gives to the quote. The API only allows values 0,1,2,3,4 and 5 as legal points.

### Response

`Response({"response": <dictionary>}, status=<HTTP status>)`


### Example Response (Points = 4)

```
{
"response": {
       "quote_text": "Bodybuilding is much like any other sport. To be successful, you must dedicate yourself 100% to your training, diet and mental approach.",
       "author": "Arnold Schwarzenegger",
       "value": "4.5",
       "ratings": 2
    }
}
```

This is a successful response with status code 200.

### Example Response (Points = 6)


`{
    "response": False
}`

This is an unsuccessful response with status code 400 as the value is greater than 5.

### Example Response (Points = bad_request)


`{
    "response": False
}`

This is an unsuccessful response with status code code 400 as the value is not an integer.
<br><br>



The API functionality can be tested via the user interface or tools like Postman. Below, some screenshots are attached that show the app works logically.

 <img width="900" alt="Picture1" src="https://user-images.githubusercontent.com/48058901/121257642-9ab3a680-c8b6-11eb-90c3-09d4948304b1.png">

(the sports quote of the day is shown as a result of the GET request)
<br><br>
 <img width="900" alt="Picture2" src="https://user-images.githubusercontent.com/48058901/121257653-9dae9700-c8b6-11eb-91a0-c742c35da681.png">

(the form input is filled)
<br><br>
<img width="900" alt="Picture3" src="https://user-images.githubusercontent.com/48058901/121257660-9f785a80-c8b6-11eb-8928-fb24aecea9bc.png">

(when the rate button is clicked, a POST request is made, and the page is updated)
 <br><br>

DailyQuote code and API document can be found in pdf form [here](https://github.com/bounswe/2021SpringGroup5/blob/master/practice-app/group5_api/dailyQuote/DAILY%20SPORTS%20QUOTE%20APP.pdf).
For more info please contact [me](https://github.com/zudiay).


<h1> Random Activity Generator API description - Author : Ozan Kılıç</h1>
<h2>Brief explanation of the API</h2>
<p>Random activity generator API is an application programming interface which shows different activities every time it asked. It generates different types of activities with different number of people.
Target user of the API is bored people as it is written at the top of the html page. For generating random activities, as a third party API, boredAPI (https://www.boredapi.com/) is used.</p>

<h2>How to Run</h2>
<ul>
	<li>Create a virtual environment</li>
	<li>Install requirements of the API.(requirements.txt)</li>
	<li>From python run the command: python3 ./manage.py migrate</li>
	<li>From python run the command: python3 ./manage.py sunserver</li>
	<li>From browser open the link: http://127.0.0.1:8000/</li>
	</ul>
	
<h2>Request and response of boredAPI</h2>
<p>It requests with get method via http://www.boredapi.com/api/activity/.</p>
<p>Result of this request is in JSON format. An example output is like that:</p>
<p>
  {
</p>
<p>
	"activity": "Learn Express.js",</p>
<p>
	"accessibility": 0.25,</p>
<p>
	"type": "education",</p>
<p>
	"participants": 1,</p>
<p>
	"price": 0.1,</p>
<p>
	"link": "https://expressjs.com/",</p>
<p>
	"key": "3943506"</p>
<p>
} 
</p>

<h2>Used Tech</h2>
<p>In the process of producing the API, Django and Django Rest Framework are used. So we used python. </p>
<p>Other than backend usage, HTML is used to show output of the API.</p>
<p>As database it is decided to use PostgreSQL. For the entire project of practise-API we used PostgreSQL as a team. </p>

<h2>Function</h2>
<h3>def showActivity(request)</h3>
<p>This function communicate with the other API. It requests Get from http://www.boredapi.com/api/activity/. And in return renders the input as activity, type, and participants. It returns JSON response as an
  output.</p>
  
  
<h2>User Interface of the API</h2>
<img src="https://user-images.githubusercontent.com/81261090/121298659-e8530200-c8fc-11eb-92d4-a0a95fcaf8da.png" class="img-responsive" alt=""> </div>


  


