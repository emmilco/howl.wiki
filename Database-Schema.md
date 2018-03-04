All columns have datatype string unless otherwise specified.

## **User**
column name       | data type     | details
--------------------------------------------------
id                | integer       | primary key
full_name         |
session_token         |
password_digest
bio
avatar_url
timestamps| datetime

## **Article**
column name       | data type     | details
--------------------------------------------------
id                | integer       | primary key
title         |
author_id         |  integer
publish_date| datetime
featured_image_url
timestamps| datetime

## **Chunk**
column name       | data type     | details
--------------------------------------------------
id                | integer       | primary key
chunkable_id        |  integer
text          |  text
url
ord| integer
content_type| string| in: [paragraph| h1| h2| h3| pull_quote| block_quote| divider| figure]
timestamps| datetime

## **Comment**
column name       | data type     | details
--------------------------------------------------
id                | integer       | primary key
article_id        |  integer
parent_id         |  integer
author_id| integer
timestamps| datetime

## **Follow**
column name       | data type     | details
--------------------------------------------------
id                | integer       | primary key
follower_id         |  integer
followee_id         |  integer
timestamps| datetime

## **Howl**
column name       | data type     | details
--------------------------------------------------
id                | integer       | primary key
howlable_id         |  integer
howler_id         |  integer
timestamps| datetime

## **Tag**
column name       | data type     | details
--------------------------------------------------
id                | integer       | primary key
tag_name        |
timestamps          |  datetime

## **Tagging**
column name       | data type     | details
--------------------------------------------------
id                | integer       | primary key
article_id        |  integer
tag_id          |  integer
timestamps| datetime
