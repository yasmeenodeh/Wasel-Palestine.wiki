## Reference Data

#### `GET http://localhost:3000/api/v1/reference-data/incident-categories`
#### `GET http://localhost:3000/api/v1/reference-data/incident-severities`
#### `GET http://localhost:3000/api/v1/reference-data/incident-statuses`
#### `GET http://localhost:3000/api/v1/reference-data/roles`

```json
{
  "Content-Type": "application/json"
}
````

* no body

```json
{
  "roles": [
    { "id": 1, "name": "admin" },
    { "id": 2, "name": "moderator" },
    { "id": 3, "name": "citizen" }
  ],
  "incidentCategories": [
    { "id": 1, "name": "closure" },
    { "id": 2, "name": "delay" },
    { "id": 3, "name": "accident" },
    { "id": 4, "name": "weather_hazard" }
  ],
  "incidentSeverities": [
    { "id": 1, "name": "low" },
    { "id": 2, "name": "medium" },
    { "id": 3, "name": "high" },
    { "id": 4, "name": "critical" }
  ],
  "incidentStatuses": [
    { "id": 1, "name": "pending" },
    { "id": 2, "name": "active" },
    { "id": 3, "name": "verified" },
    { "id": 4, "name": "closed" },
    { "id": 5, "name": "rejected" }
  ]
}
