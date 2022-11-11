![Schema](https://github.com/aselk1/Render-Deployment/blob/main/documentation/schema_screenshot.png)


Table users {
  id integer [primary key]
  email varchar [unique]
  password varchar
  username varchar [unique]
  first_name varchar
  last_name varchar
}

Table stories {
  id integer [primary key]
  title varchar
  body varchar
  user_id int [ref: > users.id]
}

Table comments {
  id int [primary key]
  body varchar
  user_id int [ref: > users.id]
  story_id int [ref: > stories.id]
}

Table likes_comments {
  user_id int [ref: > users.id]
  comment_id int [ref: > comments.id]
}

Table likes_stories {
  user_id int [ref: > users.id]
  story_id int [ref: > stories.id]
}

Table followers {
  follower_id int [ref: > users.id]
  followed_id int [ref: > users.id]
}