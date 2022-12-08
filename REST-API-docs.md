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
Example result:
```
[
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
  }
]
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
Example result:
```
{
  "code": "200",
  "description": "Scooter added",
  "content": {
    "scooterId": 500,
    "status": "inactive",
    "userId": 0,
    "properties": {
      "location": "goteborg",
      "lat": 57.70217050702175,
      "lng": 11.956726116767982,
      "speed": 0,
      "battery": 100
    },
    "log": []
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
Example result:
```
{
  "code": "200",
  "description": "Updated scooter",
  "content": {
    "scooterId": 500,
    "status": "available",
    "userId": 0,
    "properties": {
      "location": "goteborg",
      "lat": 5,
      "lng": 10,
      "speed": 0,
      "battery": 100
    },
    "log": []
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
Example result:
```
{
  "code": "200",
  "description": "Removed scooter",
  "content": {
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
  }
}
```

## Locations (Parking spots/Charging stations)
A location has the following attributes:

```
{
  "locationId",
  "properties": {
    "lat",
    "lng"
  },
  "charging",
  "rate"
}
```

### Get all locations (parking spots and charging stations) in a city
```
GET /city/:city/parking
```
Generates a `getParkingspots` RPC event:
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
    "locationId": 34,
    "properties": {
      "lat": 57.699547164654355,
      "lng": 11.979589539157711
    },
    "charging": false,
    "rate": "c"
  },
  {
    "locationId": 35,
    "properties": {
      "lat": 57.69853813372487,
      "lng": 11.977529602634274
    },
    "charging": true,
    "rate": "a"
  },
  ...
]
```
