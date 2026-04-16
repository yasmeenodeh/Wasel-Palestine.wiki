## Incidents

#### GET `/incidents`

#### GET `/incidents/:id`

#### POST `/incidents`

```json
{
  "title": "Heavy delay north of Ramallah",
  "description": "Long vehicle queue near Beit El Junction Checkpoint.",
  "latitude": 31.9405,
  "longitude": 35.211,
  "categoryId": 2,
  "severityId": 2,
  "checkpointId": 2
}
````

#### PATCH `/incidents/:id`

```json
{
  "description": "Delay eased slightly but congestion still exists.",
  "severityId": 2
}
```

#### POST `/incidents/:id/verify`

```json
{
  "changeReason": "Verified by moderator Lana."
}
```

#### POST `/incidents/:id/close`

```json
{
  "changeReason": "Checkpoint reopened and road cleared."
}
```

#### GET `/incidents/:id/status-history`

