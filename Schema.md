### Users

| column name    | data type     |        details       |
| -------------- | ------------- | -------------------- | 
| id             | int           | not null, primary key|
| username       | string        | not null, unique     |
| first_name     | string        | not null, unique     |
| last_name      | string        | not null, unique     |
| email          | string	 | not null, unique     |
| hashed_password| string	 | not null             |
| created_at     | datetime	 | not null             |
| updated_at     | datetime	 | not null             |


### Problems

| column name    | data type     |        details       |
| -------------- | ------------- | -------------------- | 
| id             | int           | not null, primary key|
| category       | string        | not null, unique     |
| difficulty     | string        | not null, unique     |
| title          | string        | not null, unique     |
| description    | string	 | not null, unique     |
| solution       | string	 | not null, unique     |
| solved         | boolean	 | not null             |
| users_id       | int	         | not null             |
| reviews_id     | int	         | not null             |
| created_at     | datetime	 | not null             |
| updated_at     | datetime	 | not null             |

### Reviews

| column name    | data type     |        details       |
| -------------- | ------------- | -------------------- | 
| id             | int           | not null, primary key|
| users_id       | int	         | not null             |
| problems_id    | int	         | not null             |
| created_at     | datetime	 | not null             |
| updated_at     | datetime	 | not null             |