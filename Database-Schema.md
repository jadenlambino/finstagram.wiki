![Screen Shot 2022-04-27 at 4 19 32 PM](https://user-images.githubusercontent.com/54949187/165646806-3925efa7-a613-406c-b728-fe4d172b19d8.png)

# Users

column name | type | constraints
--- | --- | ---
id | integer | primary key
first_name | string | not null
last_name | string | not null
username | string | not null, unique 
email | string | not null, unique 
hashed_password | string | not null

# Following

column name | type | constraints 
--- | --- | ---
id | integer | primary key
user_id | integer | not null
followed_id | integer | not null 

* user_id references Users table
* followed_id references Users table

# Followers

column name | type | constraints 
--- | --- | ---
id | integer | primary key
user_id | integer | not null
followers_id | integer | not null 

* user_id references Users table
* followers_id references Users table

# Photos

column name | type | constraints 
--- | --- | ---
id | integer | primary key
user_id | integer | not null
photo_url | string | not null
caption | string |

* user_id references Users table

# Comments 

column name | type | constraints 
--- | --- | ---
id | integer | primary key
photo_id | integer | not null
user_id | integer | not null
body | string | not null

* user_id references Users table
* photo_id references Photos table

# Likes 

column name | type | constraints 
--- | --- | ---
id | integer | primary key
photo_id | integer | not null
user_id | integer | not null

* user_id references Users table
* photo_id references Photos table
