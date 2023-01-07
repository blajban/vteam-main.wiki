# Gateway REST API documentation

## Versioning
Use /v1 with all calls like this:

```
GET /v1/api-key
GET /v1/city/:city/scooter
```

## Authentication
API key should be included as a header in all requests. Personal OAuth token should be included in all requests where loginId is required.

```
x-api-key: <api-key>
x-access-token: <user-token>
``` 

## API key
```
GET /api-key
```
Example result:
```
{
  "code": 200,
  "description": "API key generated",
  "key": "8aq2mhN65xSv1gV/6uMiWjp9mEstuHK50iFIZ984v9c="
}
```

## Launch event flows

### Rent scooter
```
GET /eventflows/rent_scooter/:scooterId/:userId/:loginId
```
Generates a `rentScooter` event:
```
{
  ...
  "data": {
    "scooterId",
    "userId"
  }  
}
```

### Park scooter
```
GET /eventflows/park_scooter/:scooterId/:loginId
```
Generates a `parkScooter` event:
```
{
  ...
  "data": {
    "scooterId"
  }  
}
```


### Start simulation
```
GET /eventflows/simulate_scooters/:loginId
```
Generates a `simulateScooters` event:
```
{
  ...
  "data": { }  
}
```

### Stop simulation
```
GET /eventflows/stop_simulation/:loginId
```
Generates a `stopSimulation` event:
```
{
  ...
  "data": { }  
}
```

### Add a number of random scooters to system
```
GET /eventflows/addRandomScooters/:city/:number/:loginId
```
Generates a `addRandomScooters` event.
```
{
  ...
  "data": {
    "number",
    "city"
  }  
}
```

## Scooters
A scooter has the following attributes:

```
{
  "_id",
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
    "_id": 1,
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
    "_id": 3,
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
GET /city/:city/scooter/:scooterId/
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
    "_id": 5,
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
POST /city/:city/scooter/:loginId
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
    "_id": 500,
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
PUT /city/:city/scooter/:scooterId/:loginId
```
Optional parameters:
```
"status"
"location"
"lat"
"lng"
"battery"
```
Generates a `updateScooter` RPC event:
```
{
  ...
  "data": {
    "_id",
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
    "_id": 500,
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
DELETE /city/:city/scooter/:scooterId/:loginId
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
    "_id": 3,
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

## Parking spots (including charging stations)
A parking spot has the following attributes:

```
{
  "parkingId",
  "location",
  "properties": {
    "lat",
    "lng"
  },
  "charging",
  "rate"
}
```

### Get all parking spots (including charging stations) in a city
```
GET /city/:city/parking
```
Generates a `getParkingSpots` RPC event:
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
    "parkingId": 34,
    "location": goteborg,
    "properties": {
      "lat": 57.699547164654355,
      "lng": 11.979589539157711
    },
    "charging": false,
    "rate": "c"
  },
  {
    "parkingId": 35,
    "location": goteborg,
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

### Add parking spot (including charging station) to a city
```
POST /city/:city/parking/:loginId
```
Required parameters:
```
location: city<string>,
object: {properties:{lat: <string>, lng: <string>}, "charging": <bool>, "rate": <string>}

```
Generates a `addParkingSpot` RPC event:
```
{
  ...
  "data": {
    location: location,
    object: object
  }  
}
```
Example result:
```
{
    "code": "200",
    "description": "Parkingspot added",
    "content": {
        "acknowledged": true,
        "insertedId": "6398fa3a14e1fbc039e116bd"
    }
}
```

### Update parking spot (including charging station) in a city
```
PUT /city/:city/parking/:loginId
```
Required parameters:
```
location: city<string>
```
Optional parameters:
```
object: {_id: <string>, properties:{lat: <string>, lng: <string>}, "charging": <bool>, "rate": <string>}
```
Generates a `updateParkingSpot` RPC event:
```
{
  ...
  "data": {
    location: location,
    object: object
  }  
}
```
Example result:
```
{
    "code": "200",
    "description": "Updated parkingspot",
    "content": {
        "acknowledged": true,
        "modifiedCount": 1,
        "upsertedId": null,
        "upsertedCount": 0,
        "matchedCount": 1
    }
}
```

### Remove parking spot in a city
```
DELETE /city/:city/parking/:loginId
```
Required parameters:
```
location: city<string>
object: {_id: <stromg>}

```
Generates a `removeParkingSpot` RPC event:
```
{
  ...
  "data": {
    location: location,
    object: object
  }  
}
```
Example result:
```
{
    "code": "200",
    "description": "Removed parkingspot",
    "content": {
        "acknowledged": true,
        "deletedCount": 1
    }
}
```

## Users
A user has the following attributes:

```
{
  "_id",
  "name",
  "mobile",
  "mail",
  "city",
  "address",
  "zip",
  "admin",
  "balance"
}
```

### Get all users
```
GET /users/:loginId
```
Generates a `getUsers` RPC event:
```
{
  ...
  "data": { }  
}
```
Example result:
```
[
  {
    "_id": 2,
    "name": "Sanna Wahlgren",
    "mobile": "0705554933",
    "mail": "sanna.wahlgren@torhamn.com",
    "city": "Torhamn",
    "address": "Torhamnsstigen 35",
    "zip": "37042",
    "admin": false,
    "balance": 0
  },
  {
    "_id": 3,
    "name": "Anni Öhrn",
    "mobile": "0705554085",
    "mail": "anni.ohrn@karlskrona.com",
    "city": "Karlskrona",
    "address": "Karlskronagatan 24",
    "zip": "37130",
    "admin": false,
    "balance": 0
  },
  ...
]
```

### Get user with specific ID
```
GET /users/:loginId/:userId
```
Generates a `getUsers` RPC event:
```
{
  ...
  "data": {
    "_id"
  }  
}
```
Example result:
```
[
  {
    "_id": 2,
    "name": "Sanna Wahlgren",
    "mobile": "0705554933",
    "mail": "sanna.wahlgren@torhamn.com",
    "city": "Torhamn",
    "address": "Torhamnsstigen 35",
    "zip": "37042",
    "admin": false,
    "balance": 0
  }
]
```

### Add user
```
POST /users/loginId
```
Required parameters:
```
"_id"
"name"
"mobile"
"mail"
"city"
"address"
"zip"
"admin"
"balance"
```
Generates a `addUser` RPC event:
```
{
  ...
  "data": {
    "_id",
    "name",
    "mobile",
    "mail",
    "city",
    "address",
    "zip",
    "admin",
    "balance"
  }  
}
```
Example result:
```
{
  "code": "200",
  "description": "User added",
  "content": {
    "_id": 25,
    "name": "Sanna Wahlgren",
    "mobile": "0705554933",
    "mail": "sanna.wahlgren@torhamn.com",
    "city": "Torhamn",
    "address": "Torhamnsstigen 35",
    "zip": "37042",
    "admin": false,
    "balance": 0
  }
}
```

### Update user
```
PUT /users/:loginId/:userId
```
Optional parameters:
```
"name"
"mobile"
"mail"
"city"
"address"
"zip"
"admin"
"balance"
```
Generates a `updateUser` RPC event:
```
{
  ...
  "data": {
    "_id",
    "name",
    "mobile",
    "mail",
    "city",
    "address",
    "zip",
    "admin",
    "balance"
  }  
}
```
Example result:
```
{
  "code": "200",
  "description": "Updated user",
  "content": {
    "_id": 25,
    "name": "Sanna Wahlgren",
    "mobile": "0705554933",
    "mail": "sanna.wahlgren@torhamn.com",
    "city": "Torhamn",
    "address": "Torhamnsstigen 35",
    "zip": "37042",
    "admin": false,
    "balance": 500
  }
}
```

### Remove user
```
DELETE /users/:loginId/:userId
```
Generates a `removeUser` RPC event:
```
{
  ...
  "data": {
    "_id"
  }  
}
```
Example result:
```
{
  "code": "200",
  "description": "Removed user",
  "content": {
    "_id": 35,
    "name": "Sanna Wahlgren",
    "mobile": "0705554933",
    "mail": "sanna.wahlgren@torhamn.com",
    "city": "Torhamn",
    "address": "Torhamnsstigen 35",
    "zip": "37042",
    "admin": false,
    "balance": 0
  }
}
```

## Invoices
An invoice have the following attributes:

```
{
  "_id"
  "userId",
  "status",
  "start": {
    "lat",
    "lng",
    "time"  
  },
  "end": {
    "lat",
    "lng",
    "time"  
  },
  "price"
}
```

### Add invoice
```
POST /invoice/:loginId
```
Required parameters:
```
"invoice": {
  "userId",
  "start": {
    "lat",
    "lng",
    "time"
  },
  "end": {
    "lat",
    "lng",
    "time
  },
  "price"
```
Generates a `addInvoice` RPC event:
```
{
  ...
  "data": {
    "userId",
    "start": {
      "lat",
      "lng",
      "time"
    },
    "end": {
      "lat",
      "lng",
      "time
    }
  }  
}
```
Example result:
```
{
  "code": "200",
  "description": "Invoice added",
  "content": {
    "_id": 1,
    "userId": 2,
    "status": "pending",
    "start": {
      "lat": "45.43344324",
      "lng": "32.454543654",
      "time": "2022-11-01|11:25:32"  
    },
    "end": {
      "lat": "58.58502",
      "lng": "58.58502",
      "time": "2022-11-01|11:32:03"
    },
    "price": 247.9
  }
}

Time given in YYYY-MM-DD|HH:MM:SS
```

### Get all invoices for a specific user
```
GET /invoice/:loginId/user/:userId
```
Generates a `getInvoices` RPC event:
```
{
  ...
  "data": {
    "userId"
  }  
}
```
Example result:
```
[
  {
    "_id": 1,
    "userId": 2,
    "status": "paid",
    "start": {
      "lat": "45.43344324",
      "lng": "32.454543654,
      "time": "2022-11-01|11:25:32"  
    },
    "end": {
      "lat": "58.58502",
      "lng": "58.58502",
      "time": "2022-11-01|11:32:03"
    },
    "price": 247.9
  },
  {
    "_id": 2,
    "userId": 2,
    "status": "pending",
    "start": {
      "lat": "45.43344324",
      "lng": "32.454543654,
      "time": "2022-11-01|11:25:32"
    },
    "end": {
      "lat": "58.58502",
      "lng": "58.58502",
      "time": "2022-11-01|11:32:03"
    },
    "price": 247.9
  },
  ...
]

Time given in YYYY-MM-DD|HH:MM:SS
```

### Get invoice with a specific ID
```
GET /invoice/:loginId/:invoiceId
```
Generates a `getInvoices` RPC event:
```
{
  ...
  "data": {
    "invoiceId"
  }  
}
```
Example result:
```
[
  {
    "_id": 1,
    "userId": 2,
    "status": "paid",
    "start": {
      "lat": "45.43344324",
      "lng": "32.454543654,
      "time": "2022-11-01|11:25:32"  
    },
    "end": {
      "lat": "58.58502",
      "lng": "58.58502",
      "time": "2022-11-01|11:32:03"
    },
    "price": 247.9
  }
]

Time given in YYYY-MM-DD|HH:MM:SS
```

## Rates
A rate has the following attributes:

```
"rateId": {
  "name",
  "id",
  "tariff"
}
```

### Get all rates
```
GET /rates
```
Generates a `getRates` RPC event:
```
{
  ...
  "data": { }  
}
```
Example result:
```
[
    {
        "_id": "6399c9588dd5e3c5c17a69c3",
        "id": "a",
        "name": "A rate name",
        "tariff": 200
    },
    {
        "_id": "6399c9588dd5e3c5c17a69c4",
        "id": "b",
        "name": "Another rate name",
        "tariff": 400
    }
]
```

### Add rate
```
POST /rates/:loginId
```
Required parameters:
```
newRate: {
id <string>
name <string>
tariff <number>
}
```
Generates a `addRate` RPC event:
```
{
  ...
  "data": {
    "id"
    "name"
    "tariff"
  }  
}
```
Example result:
```
{
    "code": "200",
    "description": "Rate added",
    "content": {
        "acknowledged": true,
        "insertedId": "6399cb8149d7719838f879a1"
    }
}
```

### Update rate
```
PUT /rates/:loginId
```
Required parameters:
```
_id: <string>
```
Optional parameters:
```
object: {id: <string>, name: <string>, tariff: <number>}
```
Generates a `updateRate` RPC event:
```
{
  ...
  "data": {
    object: {id: <string>, name: <string>, tariff: <number>}
  }  
}
```
Example result:
```
{
    "code": "200",
    "description": "Updated rate",
    "content": {
        "acknowledged": true,
        "modifiedCount": 1,
        "upsertedId": null,
        "upsertedCount": 0,
        "matchedCount": 1
    }
}
```

### Remove rate
```
DELETE /rates/:loginId
```
Required parameters:
```
_id: <string>
```
Generates a `removeRate` RPC event:
```
{
  ...
  "data": {
    _id  }  
}
```
Example result:
```
{
    "code": "200",
    "description": "Removed rate",
    "content": {
        "acknowledged": true,
        "deletedCount": 1
    }
}
```


