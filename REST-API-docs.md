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