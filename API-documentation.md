#Storage Service API (REST)

**API endpoint: <https://storage-introsde.herokuapp.com/>**

**Content-type: application/json**

##Persons

**GET /persons**  
Get all persons

* Sample output

		[
		  {
		    "idPerson": 1,
		    "firstname": "Lucky",
		    "lastname": "Luke",
		    "birthdate": "1965-02-12",
		    "healthProfile": {
		      "measures": [
		        {
		          "mid": 2,
		          "date": "2016-01-20",
		          "measureName": "weight",
		          "value": 88
		        }
		      ]
		    },
		    "goals": [
		      {
		        "gid": 105,
		        "measureName": "sleep",
		        "goalName": "Sleep more than:",
		        "value": 8,
		        "date": "2016-02-06"
		      }
		    ],
		    "imageUrl": "http://orig06.deviantart.net/5ab9/f/2011/185/3/b/smoking_might_kill_ya_by_theeyzmaster-d3kyhma.png"
		  },
		  {
		    "idPerson": 2,
		    "firstname": "Charles",
		    "lastname": "Brown",
		    "birthdate": "1950-01-10",
		    "healthProfile": {
		      "measures": [
		        {
		          "mid": 724,
		          "date": "2016-02-03",
		          "measureName": "weight",
		          "value": 79
		        }
		      ]
		    },
		    "goals": [
		      {
		        "gid": 106,
		        "measureName": "steps",
		        "goalName": "Daily steps count:",
		        "value": 10000,
		        "date": "2016-02-01"
		      }
		    ],
		    "imageUrl": "https://upload.wikimedia.org/wikipedia/fi/b/b4/CharlieBrown.jpg"
		  }
		 ]
    
**POST /persons**  
Create new person

* Parameters:
 * Person person
* Sample input

		{
		    "firstname": "Dummy",
		    "lastname": "Test",
		    "birthdate": "1965-02-12"
		}

* Sample output

		{
		  "idPerson": 104,
		  "firstname": "Dummy",
		  "lastname": "Test",
		  "birthdate": "1965-02-12",
		  "healthProfile": null,
		  "goals": null,
		  "imageUrl": null
		}

**GET /persons/{personId}**  
Get person by id

* Parameters
 * int personId
* Sample output

		{
		  "idPerson": 1,
		  "firstname": "Lucky",
		  "lastname": "Luke",
		  "birthdate": "1965-02-12",
		  "healthProfile": {
		    "measures": [
		      {
		        "mid": 2,
		        "date": "2016-01-20",
		        "measureName": "weight",
		        "value": 88
		      }
		    ]
		  },
		  "goals": [
		    {
		      "gid": 2,
		      "measureName": "steps",
		      "goalName": "Daily steps count:",
		      "value": 8000,
		      "date": "2016-01-01"
		    }
		  ],
		  "imageUrl": "http://orig06.deviantart.net/5ab9/f/2011/185/3/b/smoking_might_kill_ya_by_theeyzmaster-d3kyhma.png"
		}

**PUT /persons/{personId}**  
Update person

* Parameters:
 * Person person
 * int personId
* Sample input

		{
		    "firstname": "Test"
		}

* Sample output

		{
		  "idPerson": 1,
		  "firstname": "Test",
		  "lastname": "Luke",
		  "birthdate": "1965-02-12",
		  "healthProfile": null,
		  "goals": null,
		  "imageUrl": "http://orig06.deviantart.net/5ab9/f/2011/185/3/b/smoking_might_kill_ya_by_theeyzmaster-d3kyhma.png"
		}

**DELETE persons/{personId}**  
Delete person

* Parameters
 * int personId
* Sample output

		true


## Measures

**GET /measuretypes**  
Get measure types

* Sample output

		[
		  "weight",
		  "steps",
		  "calories",
		  "sleep"
		]

**GET /persons/{personId}/{measureType}**
Get measure history of single measure from person

* Parameters:
 * int personId
* Sample output

		[
		  {
		    "mid": 1,
		    "date": "2016-01-01",
		    "measureName": "weight",
		    "value": 90
		  },
		  {
		    "mid": 2,
		    "date": "2016-01-20",
		    "measureName": "weight",
		    "value": 88
		  }
		]

**POST /persons/{personId}/{measureType}**  
Create new measure

* Parameters:
 * Measure measure
 * int personId
 * String measureType
* Sample input

		{
		  "value": 87
		}

* Sample output 

		{
		  "mid": 886,
		  "date": "2016-02-09",
		  "measureName": "weight",
		  "value": 87
		}

**GET /persons/{personId}/{measureType}/{measureId}**  
Get single measure from person

* Parameters:
 * int personId
 * String measureType
 * int measureId
* Sample output

		{
		  "mid": 1,
		  "date": "2016-01-01",
		  "measureName": "weight",
		  "value": 90
		}

**DELETE /persons/{personId}/{measureType}/{measureId}**
Delete measure

* Parameters:
 * int personId
 * String measureType
 * int measureId
* Sample output

		true 


## Goals 


**GET /goaltypes**  
Get goal types

* Sample output

		[
		  "Daily steps count:",
		  "Daily calories less than:",
		  "Sleep more than:"
		]



**GET /persons/{personId}/goals** 
Get all goals from person

* Parameters
 * int personId
* Sample output

		[
		  {
		    "gid": 2,
		    "measureName": "steps",
		    "goalName": "Daily steps count:",
		    "value": 8000,
		    "date": "2016-01-01"
		  },
		  {
		    "gid": 3,
		    "measureName": "calories",
		    "goalName": "Daily calories less than:",
		    "value": 2000,
		    "date": "2016-01-01"
		  },
		  {
		    "gid": 105,
		    "measureName": "sleep",
		    "goalName": "Sleep more than:",
		    "value": 8,
		    "date": "2016-02-06"
		  }
		]

**GET /persons/{personId}/{measureType}/goals** 
Get all goals from person with specific measure

* Parameters
 * int personId
 * String measureType
* Sample output

		[
		  {
		    "gid": 2,
		    "measureName": "steps",
		    "goalName": "Daily steps count:",
		    "value": 9000,
		    "date": "2016-01-01"
		  }
		]


**GET /persons/{personId}/goals/{goalId}**  
Get single goal from person

* Parameters
 * int personId
 * int goalId
* Sample output

		{
		  "gid": 2,
		  "measureName": "steps",
		  "goalName": "Daily steps count:",
		  "value": 8000,
		  "date": "2016-01-01"
		}

**PUT /persons/{personId}/goals/{goalId}**  
Update person goal

* Parameters:
 * int personId
 * int goalId
* Sample input

		{
		  "value": 9000
		}

* Sample output 

		{
		  "gid": 2,
		  "measureName": "steps",
		  "goalName": "Daily steps count:",
		  "value": 9000,
		  "date": "2016-01-01"
		}

**POST /persons/{personId}/goals**  
Create new goal for person

* Parameters:
 * Goal goal
 * int personId
* Sample input

		{
		  "goalName": "Daily steps count:",
		  "value": 10000
		}

* Sample output

		{
		  "gid": 160,
		  "measureName": "steps",
		  "goalName": "Daily steps count:",
		  "value": 10000,
		  "date": "2016-02-09"
		}

**DELETE /persons/{personId}/goals/{goalId}** 
Delete goal from person

* Parameters
 * int personId
 * int goalId
* Sample output

		true

## Timelines

**GET /persons/{personId}/timelines**  
Get all timelines from person

* Parameters:
 * int personId
* Sample output

		[
		  {
		    "date": "2016-02-03",
		    "JSONString": "{'goalReached':true,'mediaType':'joke','id':404,'categories':[],'joke':'When Lucky Luke was born, he immediately had sex with the first nurse he saw. He was her first. She was his third. That afternoon.','measureType':'sleep'}",
		    "timelineId": 34
		  },
		  {
		    "date": "2016-02-03",
		    "JSONString": "{'disc_number':1,'album':{'images':[{'width':640,'url':'https://i.scdn.co/image/03438cdc9ebcc49b6f2c26055761328769694d8e','height':640},{'width':300,'url':'https://i.scdn.co/image/83217a7c713a55fe80fc688dd8bb94c8a286cc08','height':300},{'width':64,'url':'https://i.scdn.co/image/f514eb16ebecfc094665933c112ddd0469da8466','height':64}],'name':'Miami Workout Music 2016','available_markets':['AD','AR','AT','AU','BE','BG','BO','BR','CA','CH','CL','CO','CR','CY','CZ','DE','DK','DO','EC','EE','ES','FI','FR','GB','GR','GT','HK','HN','HU','IE','IS','IT','LI','LT','LU','LV','MC','MT','MX','MY','NI','NL','NO','NZ','PA','PE','PH','PL','PT','PY','RO','SE','SG','SI','SK','SV','TR','TW','US','UY'],'album_type':'compilation','href':'https://api.spotify.com/v1/albums/1eirs6rEPGHr2HU41ksD2A','id':'1eirs6rEPGHr2HU41ksD2A','type':'album','external_urls':{'spotify':'https://open.spotify.com/album/1eirs6rEPGHr2HU41ksD2A'},'uri':'spotify:album:1eirs6rEPGHr2HU41ksD2A'},'available_markets':['AD','AR','AT','AU','BE','BG','BO','BR','CA','CH','CL','CO','CR','CY','CZ','DE','DK','DO','EC','EE','ES','FI','FR','GB','GR','GT','HK','HN','HU','IE','IS','IT','LI','LT','LU','LV','MC','MT','MX','MY','NI','NL','NO','NZ','PA','PE','PH','PL','PT','PY','RO','SE','SG','SI','SK','SV','TR','TW','US','UY'],'mediaType':'runningMusic','type':'track','external_ids':{'isrc':'DEAR41539013'},'uri':'spotify:track:2roKV7k0CS1MYt33yYQqb9','duration_ms':198000,'explicit':false,'artists':[{'name':'Melbourne Kidz','href':'https://api.spotify.com/v1/artists/6S6DmEDo0JrVSNTTZuZ1dk','id':'6S6DmEDo0JrVSNTTZuZ1dk','type':'artist','external_urls':{'spotify':'https://open.spotify.com/artist/6S6DmEDo0JrVSNTTZuZ1dk'},'uri':'spotify:artist:6S6DmEDo0JrVSNTTZuZ1dk'}],'preview_url':'https://p.scdn.co/mp3-preview/ff4f8d56b6104272b0cfb88173398240e9145e04','popularity':2,'name':'Funky Beat - Fitness Motivation Mix','goalReached':false,'track_number':13,'href':'https://api.spotify.com/v1/tracks/2roKV7k0CS1MYt33yYQqb9','id':'2roKV7k0CS1MYt33yYQqb9','external_urls':{'spotify':'https://open.spotify.com/track/2roKV7k0CS1MYt33yYQqb9'},'measureType':'steps'}",
		    "timelineId": 22
		  },
		  {
		    "date": "2016-02-03",
		    "JSONString": "{'goalReached':true,'mediaType':'joke','id':59,'categories':[],'joke':'Lucky Luke once roundhouse kicked someone so hard that his foot broke the speed of light, went back in time, and killed Amelia Earhart while she was flying over the Pacific Ocean.','measureType':'sleep'}",
		    "timelineId": 1
		  }
		]

**GET /persons/{personId}/timelines/{timelineId}**  
Get single timeline from person

* Parameters:
 * int personId
 * int timelineId
* Sample output 

		{
		  "date": "2016-02-03",
		  "JSONString": "{'goalReached':true,'mediaType':'joke','id':59,'categories':[],'joke':'Lucky Luke once roundhouse kicked someone so hard that his foot broke the speed of light, went back in time, and killed Amelia Earhart while she was flying over the Pacific Ocean.','measureType':'sleep'}",
		  "timelineId": 1
		}

**POST /persons/{personId}/timelines**  
Create new timeline for person

* Parameters:
 * Timeline tl
 * int personId
* Sample input

		{
		  "JSONString": "{'goalReached':true,'mediaType':'joke','id':59,'categories':[],'joke':'Lucky Luke once roundhouse kicked someone so hard that his foot broke the speed of light, went back in time, and killed Amelia Earhart while she was flying over the Pacific Ocean.','measureType':'sleep'}"
		}

* Sample output

		{
		  "date": "2016-02-09",
		  "JSONString": "{'goalReached':true,'mediaType':'joke','id':59,'categories':[],'joke':'Lucky Luke once roundhouse kicked someone so hard that his foot broke the speed of light, went back in time, and killed Amelia Earhart while she was flying over the Pacific Ocean.','measureType':'sleep'}",
		  "timelineId": 437
		} 

**DELETE /persons/{personId}/timelines/{timelineId}**  
Delete timeline from person

* Parameters:
 * int personId
 * int timelineId
* Sample output

		true

 ## Music

**GET /music/sleep**  
Get sleeping music

* Sample output

		{
		  "disc_number": 1,
		  "album": {
		    "images": [
		      {
		        "width": 640,
		        "url": "https://i.scdn.co/image/63febc8d2999e87dbc2c4c189e388f88c9f0620a",
		        "height": 640
		      }
		    ],
		    "name": "Deep Meditation 50: Relaxation & Sleep, Yoga, Meditation, Massage, Healing Music with Nature Sounds",
		    "available_markets": [
		      "TW",
		      "US",
		      "UY"
		    ],
		    "album_type": "album",
		    "href": "https://api.spotify.com/v1/albums/1TJJbIu53P16HREaOnr1m2",
		    "id": "1TJJbIu53P16HREaOnr1m2",
		    "type": "album",
		    "external_urls": {
		      "spotify": "https://open.spotify.com/album/1TJJbIu53P16HREaOnr1m2"
		    },
		    "uri": "spotify:album:1TJJbIu53P16HREaOnr1m2"
		  },
		  "available_markets": [
		    "AD",
		    "AR"
		  ],
		  "mediaType": "sleepMusic",
		  "type": "track",
		  "external_ids": {
		    "isrc": "PLL431605125"
		  },
		  "uri": "spotify:track:7mHfTKdVsb8ZlJSZVB5EqX",
		  "duration_ms": 252133,
		  "explicit": false,
		  "artists": [
		    {
		      "name": "Meditation Music Zone",
		      "href": "https://api.spotify.com/v1/artists/7zwiFdY90oXzLh1Wz22oEq",
		      "id": "7zwiFdY90oXzLh1Wz22oEq",
		      "type": "artist",
		      "external_urls": {
		        "spotify": "https://open.spotify.com/artist/7zwiFdY90oXzLh1Wz22oEq"
		      },
		      "uri": "spotify:artist:7zwiFdY90oXzLh1Wz22oEq"
		    }
		  ],
		  "preview_url": "https://p.scdn.co/mp3-preview/e71a217881e0f4dc776fbc9c8be71b4516e5e0b2",
		  "popularity": 53,
		  "name": "Deep Meditation",
		  "track_number": 1,
		  "href": "https://api.spotify.com/v1/tracks/7mHfTKdVsb8ZlJSZVB5EqX",
		  "id": "7mHfTKdVsb8ZlJSZVB5EqX",
		  "external_urls": {
		    "spotify": "https://open.spotify.com/track/7mHfTKdVsb8ZlJSZVB5EqX"
		  }
		}


**GET /music/run**  
Get running music

* Sample output

		{
		  "disc_number": 1,
		  "album": {
		    "images": [
		      {
		        "width": 640,
		        "url": "https://i.scdn.co/image/31cec24b14b203bd7d158ec27ba6e4f4902ca968",
		        "height": 640
		      },
		      {
		        "width": 300,
		        "url": "https://i.scdn.co/image/344265106d45b5d92799d4e4d553d92ee9c64d4b",
		        "height": 300
		      },
		      {
		        "width": 64,
		        "url": "https://i.scdn.co/image/5d583675c3786ec02105487f725e73d28071f75f",
		        "height": 64
		      }
		    ],
		    "name": "Running Exercise",
		    "available_markets": [
		      "DK",
		      "DO"
		    ],
		    "album_type": "album",
		    "href": "https://api.spotify.com/v1/albums/0F4wHMlVw7To4N8gvhHbxp",
		    "id": "0F4wHMlVw7To4N8gvhHbxp",
		    "type": "album",
		    "external_urls": {
		      "spotify": "https://open.spotify.com/album/0F4wHMlVw7To4N8gvhHbxp"
		    },
		    "uri": "spotify:album:0F4wHMlVw7To4N8gvhHbxp"
		  },
		  "available_markets": [
		    "US",
		    "UY"
		  ],
		  "mediaType": "runningMusic",
		  "type": "track",
		  "external_ids": {
		    "isrc": "GBPS81515079"
		  },
		  "uri": "spotify:track:1D1mMb5o97J9LKE2Qoqnmj",
		  "duration_ms": 229173,
		  "explicit": false,
		  "artists": [
		    {
		      "name": "Running Music Workout",
		      "href": "https://api.spotify.com/v1/artists/32skeNmfHjpCa2bb0iiNeN",
		      "id": "32skeNmfHjpCa2bb0iiNeN",
		      "type": "artist",
		      "external_urls": {
		        "spotify": "https://open.spotify.com/artist/32skeNmfHjpCa2bb0iiNeN"
		      },
		      "uri": "spotify:artist:32skeNmfHjpCa2bb0iiNeN"
		    }
		  ],
		  "preview_url": "https://p.scdn.co/mp3-preview/660e4aad9e3f4b6d0c6598a153eaca40f4d1423b",
		  "popularity": 28,
		  "name": "DJ Got Us Fallin' in Love (120 BPM)",
		  "track_number": 7,
		  "href": "https://api.spotify.com/v1/tracks/1D1mMb5o97J9LKE2Qoqnmj",
		  "id": "1D1mMb5o97J9LKE2Qoqnmj",
		  "external_urls": {
		    "spotify": "https://open.spotify.com/track/1D1mMb5o97J9LKE2Qoqnmj"
		  }
		}

## Joke

**GET /joke**  
Get joke

* Query parameters:    
 * String firstname
 * String lastname
* Sample output

		{
		  "mediaType": "joke",
		  "id": 131,
		  "categories": [],
		  "joke": "Scotty in Star Trek often says &quot;Ye cannae change the laws of physics.&quot; This is untrue. Chuck Norris can change the laws of physics. With his fists."
		}

## Recipe

**GET /recipe**  
Get recipe

* Sample output

		{
		  "image": "https://www.edamam.com/web-img/357/35757723f7e4286b9809fe2fb0972e98.jpg",
		  "shareAs": "http://www.edamam.com/recipe/dinner-tonight-gallo-pinto-5cb5b01e7e5eff316ef4a8c68b41bddd/dinner+tonight/600-cal/low-fat",
		  "cautions": [],
		  "healthLabels": [
		    "Vegan",
		    "Vegetarian"
		    "Egg-Free"
		  ],
		  "mediaType": "recipe",
		  "label": "Dinner Tonight: Gallo Pinto",
		  "source": "Serious Eats",
		  "calories": 1116.603,
		  "uri": "http://www.edamam.com/ontologies/edamam.owl#recipe_5cb5b01e7e5eff316ef4a8c68b41bddd",
		  "url": "http://www.seriouseats.com/recipes/2009/05/dinner-tonight-gallo-pinto.html",
		  "sourceIcon": "http://www.seriouseats.com/favicon.ico",
		  "totalNutrients": {
		    "VITB6A": {
		      "unit": "mg",
		      "quantity": 1.45257,
		      "label": "Vitamin B6"
		    },
		  },
		  "dietLabels": [
		    "High-Fiber",
		    "Low-Fat"
		  ],
		  "yield": 2,
		  "totalWeight": 692.323495551628,
		  "digest": [
		    {
		      "schemaOrgTag": "carbohydrateContent",
		      "sub": [
		        {
		          "schemaOrgTag": "fiberContent",
		          "total": 37.2979,
		          "unit": "g",
		          "daily": 149.1916,
		          "hasRDI": true,
		          "label": "Fiber",
		          "tag": "FIBTG"
		        },
		        {
		          "schemaOrgTag": "sugarContent",
		          "total": 16.69432,
		          "unit": "g",
		          "daily": 0,
		          "hasRDI": false,
		          "label": "Sugars",
		          "tag": "SUGAR"
		        }
		      ],
		      "total": 191.43335000000002,
		      "unit": "g",
		      "daily": 63.81111666666668,
		      "hasRDI": true,
		      "label": "Carbs",
		      "tag": "CHOCDF"
		    }
		  ],
		  "ingredients": [
		    {
		      "quantity": 1,
		      "measure": "cup",
		      "weight": 158,
		      "text": "1 cup cooked rice",
		      "food": "cooked rice"
		    },
		    {
		      "quantity": 1,
		      "measure": "cup",
		      "weight": 202,
		      "text": "1 cup of canned beans, with liquid",
		      "food": "beans"
		    },
		    {
		      "quantity": 4,
		      "measure": "tbsp",
		      "weight": 64,
		      "text": "4 tablespoons salsa lizano (or worcestershire sauce)",
		      "food": "salsa"
		    }
		  ],
		  "totalDaily": {
		    "VITB6A": {
		      "unit": "%",
		      "quantity": 72.6285,
		      "label": "Vitamin B6"
		    },
		    "ENERC_KCAL": {
		      "unit": "%",
		      "quantity": 55.83015,
		      "label": "Energy"
		    }
		  },
		  "ingredientLines": [
		    "1 cup cooked rice",
		    "1 cup of canned beans, with liquid",
		    "4 tablespoons salsa lizano (or worcestershire sauce)",
		  ]
		}


