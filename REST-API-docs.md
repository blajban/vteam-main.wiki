# Gateway REST API documentation

## Scooters
A scooter has the following attributes:

```
{
  "scooterId",
  "status",
  "userId",
  "properties": {
    "location",
    "lat",
    "lng",
    "speed",
    "battery"
  }
}
```

### Get all scooters in a city
```
GET /city/:city/scooter
```
Generates a `getScooters` RPC event:
```
{
  ...
  "data": {
    "location"
  }  
}
```
Example result:
```
[
    {
        "scooterId": 1,
        "status": "inactive",
        "userId": 0,
        "properties": {
            "location": "goteborg",
            "lat": 57.70217050702175,
            "lng": 11.988655132881263,
            "speed": "0",
            "battery": "100"
        },
        "log": []
    },
    {
        "scooterId": 3,
        "status": "inactive",
        "userId": 0,
        "properties": {
            "location": "goteborg",
            "lat": 57.6944650257589,
            "lng": 11.987281841865638,
            "speed": "0",
            "battery": "100"
        },
        "log": []
    },
    {
        "scooterId": 5,
        "status": "inactive",
        "userId": 0,
        "properties": {
            "location": "goteborg",
            "lat": 57.68767550557455,
            "lng": 11.975608868232825,
            "speed": "0",
            "battery": "100"
        },
        "log": []
    },
    ...
]
```

### Get scooter with specific ID in a city
```
GET /city/:city/scooter/:scooterId
```
Generates a `getScooters` RPC event:
```
{
  ...
  "data": {
    "location",
    "scooterId"
  }  
}
```

### Add scooter to a city
```
POST /city/:city/scooter
```
Required parameters:
```
"lng"
"lat"
```
Generates a `addScooter` RPC event:
```
{
  ...
  "data": {
    "lng",
    "lat",
    "location"
  }  
}
```
### Update scooter in a city
```
PUT /city/:city/scooter/:scooterId
```
Optional parameters:
```
"status"
"location"
"lat"
"lng"
```
Generates a `updateScooter` RPC event:
```
{
  ...
  "data": {
    "scooterId",
    "status",
    "location",
    "lat",
    "lng"
  }  
}
```
### Remove scooter in a city
```
DELETE /city/:city/scooter/:scooterId
```
Generates a `removeScooter` RPC event:
```
{
  ...
  "data": {
    "scooterId"
  }  
}
```