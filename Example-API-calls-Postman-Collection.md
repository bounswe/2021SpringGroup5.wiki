This is an example postman collection. You can find 4 request here.

* login
* create event
* create equipment
* search event

```json
{
	"info": {
		"_postman_id": "aef655c0-7a0b-4efd-8bef-e5d81c328913",
		"name": "New Collection",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": "server_login",
			"request": {
				"auth": {
					"type": "noauth"
				},
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\r\n    \"actor\": {\r\n        \"type\": \"Person\",\r\n        \"username\": \"crazy_girl\",\r\n        \"password\": \"123\"\r\n    }\r\n}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "3.122.41.188:8000/login",
					"host": [
						"3",
						"122",
						"41",
						"188"
					],
					"port": "8000",
					"path": [
						"login"
					]
				}
			},
			"response": []
		},
		{
			"name": "server_search_event_post",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "username",
							"value": "crazy_girl",
							"type": "string"
						},
						{
							"key": "password",
							"value": "123",
							"type": "string"
						}
					]
				},
				"method": "POST",
				"header": [
					{
						"key": "X-CSRFTOKEN",
						"value": "RSnJMIsH7RwT5AGU9bKVtAhLPJPcPA32agAoqYM1IOKCdkLNnqmUeAACswxram5P",
						"type": "text"
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{\r\n    \"status\": \"upcoming\",\r\n    \"search_query\": \"basketball\",\r\n    \"sort_func\": {\r\n        \"isSortedByLocation\": false\r\n    },\r\n    \"filter_func\": {\r\n        \"location\": null,\r\n        \"sportType\": \"\",\r\n        \"date\": null,\r\n        \"capacity\": \"open to applications\"\r\n    }\r\n}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "http://3.122.41.188:8000/search/search_event/",
					"protocol": "http",
					"host": [
						"3",
						"122",
						"41",
						"188"
					],
					"port": "8000",
					"path": [
						"search",
						"search_event",
						""
					]
				}
			},
			"response": []
		},
		{
			"name": "server_create_event_post",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "password",
							"value": "123",
							"type": "string"
						},
						{
							"key": "username",
							"value": "crazy_girl",
							"type": "string"
						}
					]
				},
				"method": "POST",
				"header": [
					{
						"key": "X-CSRFTOKEN",
						"value": "RSnJMIsH7RwT5AGU9bKVtAhLPJPcPA32agAoqYM1IOKCdkLNnqmUeAACswxram5P",
						"type": "text"
					}
				],
				"body": {
					"mode": "formdata",
					"formdata": [
						{
							"key": "image",
							"contentType": "image/jpeg",
							"type": "file",
							"src": "hali saha.jpg"
						},
						{
							"key": "json",
							"value": "{\n      \"@context\":\"https://www.w3.org/ns/activitystreams\",\n      \"summary\":\"Sally is creating an event post\",\n      \"type\":\"Create\",\n      \"actor\":{\n         \"type\":\"Person\",\n         \"name\":\"Sally\",\n         \"surname\":\"Sparrow\",\n         \"username\":\"crazy_girl\",\n         \"Id\":3\n      },\n      \"object\":{\n         \"type\":\"EventPost\",\n         \"owner_id\":3,\n         \"post_name\":\"Haftaya Mac Var\",\n         \"sport_category\":\"football\",\n         \"longitude\":12.345,\n         \"latitude\":34.5678,\n         \"description\":\"We need 5 player to hali saha\",\n         \"pathToEventImage\":null,\n         \"date_time\":\"2022-02-10 10:30\",\n         \"participant_limit\":5,\n         \"spectator_limit\":0,\n         \"rule\":\"Be kind!\",\n         \"equipment_requirement\":\"no equipment required\",\n         \"location_requirement\":\"\",\n         \"contact_info\":\"05415555555\",\n         \"skill_requirement\":\"beginner\",\n         \"repeating_frequency\":1,\n         \"badges\":[\n            {\n               \"id\":1,\n               \"name\":\"friendly\",\n               \"description\":\"You are a friendly player\",\n               \"pathToBadgeImage\":\"\"\n            }\n         ]\n      }\n   }",
							"contentType": "application/json",
							"type": "text"
						}
					]
				},
				"url": {
					"raw": "http://3.122.41.188:8000/post/create_event_post/",
					"protocol": "http",
					"host": [
						"3",
						"122",
						"41",
						"188"
					],
					"port": "8000",
					"path": [
						"post",
						"create_event_post",
						""
					]
				}
			},
			"response": []
		},
		{
			"name": "server_create_equipment_post",
			"request": {
				"auth": {
					"type": "basic",
					"basic": [
						{
							"key": "username",
							"value": "crazy_girl",
							"type": "string"
						},
						{
							"key": "password",
							"value": "123",
							"type": "string"
						}
					]
				},
				"method": "POST",
				"header": [
					{
						"key": "X-CSRFTOKEN",
						"value": "RSnJMIsH7RwT5AGU9bKVtAhLPJPcPA32agAoqYM1IOKCdkLNnqmUeAACswxram5P",
						"type": "text"
					}
				],
				"body": {
					"mode": "formdata",
					"formdata": [
						{
							"key": "image",
							"contentType": "image/jpeg",
							"type": "file",
							"src": "tennis.jpg"
						},
						{
							"key": "json",
							"value": "{\n   \"@context\":\"https://www.w3.org/ns/activitystreams\",\n   \"summary\":\"Sally is creating an equipment post\",\n   \"type\":\"Create\",\n   \"actor\":{\n      \"type\":\"Person\",\n      \"Id\":3,\n      \"name\":\"Sally\",\n      \"surname\":\"Sparrow\",\n      \"username\":\"crazy_girl\"\n   },\n   \"object\":{\n      \"type\":\"EquipmetPost\",\n      \"owner_id\":3,\n      \"post_name\":\"Raket satiyorum\",\n      \"sport_category\":\"tennis\",\n      \"longitude\":12.345,\n      \"latitude\":34.5678,\n      \"description\":\"eski tenis raketimi satiyorum\",\n      \"pathToEquipmentPostImage\":null,\n      \"link\":\"https://www.adidas.com.tr/tr\"\n   }\n}",
							"contentType": "application/json",
							"type": "text"
						}
					]
				},
				"url": {
					"raw": "http://3.122.41.188:8000/post/create_equipment_post/",
					"protocol": "http",
					"host": [
						"3",
						"122",
						"41",
						"188"
					],
					"port": "8000",
					"path": [
						"post",
						"create_equipment_post",
						""
					]
				}
			},
			"response": []
		}
	]
}
```