#db schema

## `users`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| username | string | not null, unique |
| email | string | not null, unique |
| password | string | not null |
| avatar | text | nullable |
| phone | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
