All columns have datatype string unless otherwise specified.

* **User**
* id, integer, primary key
* full_name
* session_token
* password_digest
* bio
* avatar_url
* timestamps, datetime

* **Article**
* id, integer, primary key
* title
* author_id, integer
* publish_date, datetime
* featured_image_url
* timestamps, datetime

* **Chunk**
* id, integer, primary key
* chunkable_id, integer
* article_id, integer
* text
* url
* ord, integer
* content_type, string, in: [paragraph, h1, h2, h3, pull_quote, block_quote, divider, figure]
* timestamps, datetime

* **Comment**
* id, integer, primary key
* article_id, integer
* parent_id, integer
* author_id, integer
* timestamps, datetime

* **Follow**
* id, integer, primary key
* follower_id, integer
* followee_id, integer
* timestamps, datetime

* **Howl**
* id, integer, primary key
* howlable_id, integer
* howler_id, integer
* timestamps, datetime

* **Tag**
* id, integer, primary key
* tag_name
* timestamps, datetime

* **Tagging**
* id, integer, primary key
* article_id, integer
* tag_id, integer
* timestamps, datetime
