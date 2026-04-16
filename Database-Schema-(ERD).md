## Database Schema (ERD)

The database name is:

- `advanced_wasel_palestine`

ERD image:

<img width="1918" height="2706" alt="advanced_wasel_palestine" src="https://github.com/user-attachments/assets/c262751c-9e47-4776-b8ae-2c57bbcdcf7a" />

Database explanation PDF:

- [advanced_wasel_palestine.pdf](./advanced_wasel_palestine.pdf)

Current database coverage includes `23` tables across authentication, incidents, reporting, alerts, route estimation, gamification, image analysis, and external API caching/logging.

Main entity groups:

- Identity and authorization: `roles`, `users`
- Mobility monitoring: `checkpoints`, `checkpoint_status_history`, `incidents`, `incident_status_history`
- Reference data: `incident_categories`, `incident_severities`, `incident_statuses`
- Crowdsourced reporting: `reports`, `report_votes`, `report_moderation_actions`
- AI vision and media support: `report_images`, `report_image_analyses`
- Gamification: `user_points_ledger`
- Alerts: `alert_subscriptions`, `alerts`
- Route intelligence: `route_estimations`, `route_estimation_constraints`, `route_estimation_factors`
- Auditing: `audit_logs`
- External integration support: `external_api_caches`, `external_api_request_logs`