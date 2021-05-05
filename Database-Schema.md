
[DrawSQL Diagram](https://drawsql.app/jim-1/diagrams/mise-en#)
___

## `events`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name    | varchar(100)| not null          |
| locationName   | varchar(200)    | not null                  |
| location  | varchar(300)  | not null                  |
| description  | text | not null                  |
| date  | date | not null                  |
| startTime  | time | not null                  |
| type  | varchar(100) | not null                  |
| totalCost  | int |                 |
| availableSpots  | int |                   |
| thingsNeeded  | text |                 |
| hostId  | int |    foreign key             |
| createdAt  | datetime  | not null              |
| updatedAt  | datetime  | not null              |

* `hostId` references `users` table (Many-to-one)
&nbsp;
___

## `attendees`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name     | varchar(100)   | no null  |
| contactInfo     | varchar(250)   |  |
| attendeeEmail  | varchar(200) | not null                  |
| attendeeURLId      | integer| not null, unique, foreign key|
| going     | boolean | not null, default=false              |
| eventId   | int | not null, foreign key  |  
| host    | boolean | not null, default=false              |
| createdAt  | datetime  | not null              |
| updatedAt  | datetime  | not null              |

* `eventId` references `events` table (Many-to-one)
&nbsp;
___

## `mealplans`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| eventId    | integer   | not null, foreign key |
| name   | varchar   | not null|
| createdAt    | datetime  | not null              |
| updatedAt    | datetime  | not null              |


* `eventId` references `events` table (Many-to-one)
&nbsp;
___

## `items`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| mealPlanId        | integer   | not null, foreign key |
| thing       | varchar(100)    | not null              |
| quantity       | int    | not null, default=0               |
| unit      | varchar(100)    |     not null          |
| createdAt    | datetime  | not null              |
| updatedAt    | datetime  | not null              |

* `mealPlanId` references `mealplans` table (Many-to-one)
&nbsp;
___

## `comments`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| attendeeId   | int | not null, foreign key  |  
| comment    | varchar(250)  | not null              |
| createdAt    | datetime  | not null              |
| updatedAt    | datetime  | not null              |

* `attendeeId` references `attendees` table (Many-to-one)
* `eventId` references `events` table (Many-to-one)
&nbsp;

___

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstName          | varchar(50)   | not null     |
| lastName          | varchar(50)| not null     |
| email       | varchar(75)| not null, unique |
| username    | varchar(50)| not null, unique          |       
| hashedPassword    | string    | not null                  |
| createdAt  | datetime  | not null                  |
| updatedAt  | datetime  | not null                  |

&nbsp;

