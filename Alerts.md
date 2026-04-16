## Alerts

#### GET `/alerts/subscriptions`

#### POST `/alerts/subscriptions`

```json
{
  "geographicArea": "circle:32.2211,35.2544,12",
  "categoryId": 1
}
````

#### PATCH `/alerts/subscriptions/:id`

```json
{
  "geographicArea": "circle:31.9038,35.2034,12",
  "categoryId": 2
}
```

#### POST `/alerts/subscriptions/:id/deactivate`

#### POST `/alerts/subscriptions/:id/reactivate`

#### GET `/alerts`

#### POST `/alerts/:id/read`