## API Design Rationale

The API is versioned through:

- `/api/v1/...`

Design decisions:

- REST-first design for interoperability and clarity
- feature-oriented modules to keep the codebase maintainable
- role-based authorization for protected actions
- DTO-based validation for request safety
- pagination, sorting, and filtering on read-heavy resources
- hybrid persistence approach:
  - `TypeORM ORM` for entities, relations, writes, and standard application persistence
  - `raw SQL queries` for selected read-heavy and aggregation-heavy endpoints

Examples of resource design:

- `incidents` supports listing, filtering, sorting, verification, and closing
- `reports` supports creation, voting, moderation, image upload, trust scoring, and leaderboard retrieval
- `route-estimation` supports estimation, retrieval, and recalculation
- `alerts` supports subscriptions, alert listing, and state updates

Authentication design:

- `JWT access token`
- `JWT refresh token`
- password hashing with `bcrypt`
- rate limiting and account lock protection