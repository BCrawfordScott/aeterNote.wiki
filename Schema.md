# Database Schema

### Users

|Column|Data-type|Details|
|---|---|---|
|id|integer|not null, primary key|
|email|string|not null, unique, index|
|password_digest|string|not null, unique to email|
|session_token|string|not null, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

### Notebooks

|Column|Data-type|Details|
|---|---|---|
|id|integer|not null, primary key|
|title|string|not null, unique on user_id|
|user_id|integer|not null, index, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

### Notes

|Column|Data-type|Details|
|---|---|---|
|id|integer|not null, primary key|
|title|string|not null, unique on notebook_id, index|
|content|string|not null|
|user_id|integer|not null, foreign key|
|notebook_id|integer|not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

### Tags

|Column|Data-type|Details|
|---|---|---|
|id|integer|not null, primary key|
|label|string|not null, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

### Taggings

|Column|Data-type|Details|
|---|---|---|
|id|integer|not null, primary key|
|note_id|integer|not null, foreign key, unique on user_id|
|user_id|integer|not null, foreign key, unique on note_id|
|created_at|datetime|not null|
|updated_at|datetime|not null|

