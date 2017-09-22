## users

column name | data type | details  
--- | --- | ---
id | integer | not null, primary key
username | string | not null, indexed
email | string | not null, indexed, unique
img_url | string | not null
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null

* user has_many albums
* user has_many photos
* user has_many comments

## comments

column name	|data type	|details
--- | --- | ---
id	|integer	|not null, primary key
body	|string	|not null
author_id	|integer	|not null, indexed, foreign key
created_at	|datetime	|not null

* author_id references users
* comment belongs_to user

## photos

column name	|data type	|details
--- | --- | ---
id	|integer	|not null, primary key
owner_id	|integer	|not null, indexed, foreign key
upload_date	|datetime	|not null
img_url | string | not null
title | string | not null
description | string | not null

* owner_id references users
* photo belongs_to user
* photo belongs_to album
* photo has_many tags

## albums

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
owner_id | integer | not null, indexed, foreign key
photo_id | integer | not null, foreign key
title | string | not null
description | string | not null

* album has_many photos
* album belongs_to user

## tags

column name | data type | details
--- | --- | ---
id | integer | not null, primary key
tag_name | string | not null
item_id | integer | not null, foreign key
item | string | not null

* tags belong_to photos and albums
