## Checkpoints
#### GET `/checkpoints`

Query:
- page, limit, status, search

#### GET `/checkpoints/:id`

#### POST `/checkpoints`

```json
{
  "name": "Huwara Checkpoint - Nablus",
  "latitude": 32.1644,
  "longitude": 35.2829,
  "currentStatus": "active",
  "description": "Main checkpoint south of Nablus."
}
````

#### PATCH `/checkpoints/:id`

```json
{
  "currentStatus": "restricted",
  "description": "Traffic movement partially restricted."
}
```

#### GET `/checkpoints/:id/status-history`

#### POST `/checkpoints/:id/status-history`

```json
{
  "newStatus": "active",
  "changeNote": "Updated after field verification."
}
