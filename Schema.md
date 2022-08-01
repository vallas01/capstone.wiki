![database](https://user-images.githubusercontent.com/95183136/182262571-6696b294-4bf0-49ef-af06-147dcfa96653.PNG)

## `users`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| first_name | string | not null|
| last_name | string | not null|
| email | string | not null, unique |
| password | string | not null |
| avatar | text | nullable |
| phone | integer | not null, unique |


## `reservations`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| user_id | integer | not null, foreign key|
| date | string | not null |
| location | string | not null |
| package | integer| nullable |
| total| integer| nullable |
| order_id | integer | not null |
* `user_id` references `users` table
* `order_id` references `orders` table

## `orders`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| reservation_id | integer | not null, foreign key|
| prod1 | string | not null, unique |
| price1 | integer | not null |
| quant1 | integer | nullable |
| image1 | text | nullable |
| prod2 | string | not null, unique |
| price2 | integer | not null |
| quant2 | integer | nullable |
| image2 | text | nullable |
| prod3 | string | not null, unique |
| price3 | integer | not null |
| quant3 | integer | nullable |
| image3 | text | nullable |
| prod4 | string | not null, unique |
| price4 | integer | not null |
| quant4 | integer | nullable |
| image4 | text | nullable |
| prod5 | string | not null, unique |
| price5 | integer | not null |
| quant5 | integer | nullable |
| image5 | text | nullable |
| prod6 | string | not null, unique |
| price6 | integer | not null |
| quant6 | integer | nullable |
| image6 | text | nullable |
| prod7| string | not null, unique |
| price7 | integer | not null |
| quant7 | integer | nullable |
| image7 | text | nullable |
| prod8 | string | not null, unique |
| price8 | integer | not null |
| quant8 | integer | nullable |
| image8 | text | nullable |
| prod9 | string | not null, unique |
| price9 | integer | not null |
| quant9 | integer | nullable |
| image9 | text | nullable |
| prod10 | string | not null, unique |
| price10 | integer | not null |
| quant10 | integer | nullable |
| image10 | text | nullable |


## `reviews`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| user_id | integer | not null, foreign key|
| text | text | not null |
| rating | integer | not null |
* `user_id` references `users` table

