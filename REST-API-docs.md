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

## Get all scooters
```
GET /city/:city/scooter
```

