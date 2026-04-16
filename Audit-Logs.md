## Audit Logs

#### GET `/audit-logs`

## Route Estimation

#### GET `/route-estimation`

#### GET `/route-estimation/:id`

#### POST `/route-estimation/estimate`

```json
{
  "startLat": 32.2211,
  "startLng": 35.2544,
  "endLat": 31.8996,
  "endLng": 35.2042,
  "avoidCheckpoints": true,
  "avoidAreas": ["Huwara", "Beit El"]
}
````

#### POST `/route-estimation/:id/recalculate`