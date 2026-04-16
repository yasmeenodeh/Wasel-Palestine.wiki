## Reports

#### GET `/reports`

#### GET `/reports/top-contributors`

#### GET `/reports/:id`

#### POST `/reports`

```json
{
  "latitude": 32.1677,
  "longitude": 35.2834,
  "categoryId": 1,
  "description": "Checkpoint traffic is almost stopped near Huwara and vehicles are barely moving.",
  "reportedAt": "2026-04-12T10:30:00.000Z"
}
````

#### POST `/reports/:id/votes`

```json
{
  "voteType": "confirm"
}
```

#### POST `/reports/:id/images`

```json
{
  "imageUrl": "https://assets.wasel.ps/uploads/nablus_broken_vehicle_accident.jpg",
  "mediaType": "accident",
  "caption": "Broken vehicle near Nablus city entrance."
}
```

#### POST `/reports/:id/approve`

```json
{
  "actionNote": "Approved after matching citizen confirmations."
}
```

#### POST `/reports/:id/reject`

```json
{
  "actionNote": "Rejected because no field evidence confirmed the report."
}
```

#### POST `/reports/:id/flag-abuse`

```json
{
  "actionNote": "Suspicious repetition pattern from the same source."
}
```

#### POST `/reports/:id/merge`

```json
{
  "targetReportId": "1",
  "actionNote": "Merged duplicate Huwara closure report."
}
```

#### POST `/reports/:id/convert-to-incident`

```json
{
  "title": "Weather hazard south of Nablus",
  "severityId": 4,
  "checkpointId": 1,
  "actionNote": "Converted to incident after moderator review."
}