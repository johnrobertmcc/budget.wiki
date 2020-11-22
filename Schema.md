## Users

|Column | Data   |  Details |
|---|---|---|
|  id |  integer | not null, unique  |
|  username |  string |  unique, indexed, not null |
|  email |  string |  unique, indexed, not null |
|  password_digest | string  | not null  |  
|  session_token |  string | not null, indexed  |  
| created_at |  integer | not null |  
| updated_at |  integer | not null |  


## Expenses
|Column | Data   |  Details |
|---|---|---|
| id  |  integer |  primary key |
| user_id | integer  | not null |
| comments  | string  | not null |
| category_id  | integer  | not null |
| date  | integer/date  | not null |
| created_at |  integer | not null |  
| updated_at |  integer | not null |  
> belongs_to user, has_one category


## category
|Column | Data   |  Details |
|---|---|---|
| created_at |  integer | not null |  
| updated_at |  integer | not null |  
| id  | integer  | not null |
| user_id  |  integer | not null  |
| name  |  string | not null  |
> belongs_to expenses

## category_joins
|Column | Data   |  Details |
|---|---|---|
| expense_id  |  integer |  primary key |
| category_id  | integer  | not null |
| id  | integer  | not null |

