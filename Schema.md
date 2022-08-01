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

## `reservations`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| user_id | integer | not null, foreign key|
| date | string | not null, unique |
| location | string | not null |
| package | integer| nullable |
| total| integer| nullable |
| order_id | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `user_id` references `users` table
* `order_id` references `orders` table

## `orders`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| prod1 | string | not null, unique |
| price1 | integer | not null |
| quant1 | text | nullable |
| image1 | text | nullable |
| prod2 | string | not null, unique |
| price2 | integer | not null |
| quant2 | text | nullable |
| image2 | text | nullable |
| prod3 | string | not null, unique |
| price3 | integer | not null |
| quant3 | text | nullable |
| image3 | text | nullable |
| prod4 | string | not null, unique |
| price4 | integer | not null |
| quant4 | text | nullable |
| image4 | text | nullable |
| prod5 | string | not null, unique |
| price5 | integer | not null |
| quant5 | text | nullable |
| image5 | text | nullable |
| prod6 | string | not null, unique |
| price6 | integer | not null |
| quant6 | text | nullable |
| image6 | text | nullable |
| prod7| string | not null, unique |
| price7 | integer | not null |
| quant7 | text | nullable |
| image7 | text | nullable |
| prod8 | string | not null, unique |
| price8 | integer | not null |
| quant8 | text | nullable |
| image8 | text | nullable |
| prod9 | string | not null, unique |
| price9 | integer | not null |
| quant9 | text | nullable |
| image9 | text | nullable |
| prod10 | string | not null, unique |
| price10 | integer | not null |
| quant10 | text | nullable |
| image10 | text | nullable |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## `reviews`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| user_id | integer | not null, foreign key|
| text | text | not null |
| rating | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `user_id` references `users` table

