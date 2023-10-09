# Postgres Database Schema

## `users`

| column name     |  data type |  details                |   
|-----------------|------------|-------------------------|
|`id`             |bigint      |not null, primary key    |  
|`username`       |string      |not null, indexed, unique|     
|`phone_number`   |string      |not null, indexed, unique| 
|`bio`            |string      |                         |  
|`password_digest`|string      |not null                 | 
|`session_token`  |string      |not null, indexed, unique| 
|`created_at`     |datetime    |not null                 | 
|`updated_at`     |datetime    |not null                 | 

- `has_many :events`
- `has_many :rsvps`
- `has_many :comments`
- `has_many :socials`
- `has_many :achievements`

## `events`
| column name     |  data type |  details                |   
|-----------------|------------|-------------------------|
|`id`             |bigint      |not null, primary key    |  
|`title`          |string      |not null                 |  
|`description`    |string      |                         |
|`location`       |string      |                         |    
|`date/time`      |datetime    |                         | 
|`capacity`       |integer     |                         | 
|`cost`           |integer     |                         | 
|`author_id`      |bigint      |not null, indexed, foreign key| 
|`created_at`     |datetime    |not null                 | 
|`updated_at`     |datetime    |not null                 | 

- `author_id` references `users`
- `belongs_to :author`
- `has_many :comments`
- `has_many :rsvps`

## `rsvps`
| column name     |  data type |  details                |   
|-----------------|------------|-------------------------|
|`id`             |bigint      |not null, primary key    |    
|`status`         |string      |not null                 |
|`user_id`        |bigint      |not null, indexed, foreign key| 
|`event_id`       |bigint      |not null, indexed, foreign key| 
|`created_at`     |datetime    |not null                 | 
|`updated_at`     |datetime    |not null                 | 

- index on `[event_id, user_id], unique: true`
- `belongs_to :user`
- `belongs_to :event`

## `comments`
| column name     |  data type |  details                |   
|-----------------|------------|-------------------------|
|`id`             |bigint      |not null, primary key    |    
|`body`           |string      |not null                 |
|`author_id`      |bigint      |not null, indexed, foreign key| 
|`event_id`       |bigint      |not null, indexed, foreign key| 
|`created_at`     |datetime    |not null                 | 
|`updated_at`     |datetime    |not null                 | 

- `author_id` references `users`
- `belongs_to :user`
- `belongs_to :event`

## `socials`
| column name     |  data type |  details                |   
|-----------------|------------|-------------------------|
|`id`             |bigint      |not null, primary key    |  
|`user_id`        |bigint      |not null, indexed, foreign key| 
|`platform`       |string      |not null                 |  
|`handle`         |string      |not null                 |  

- `belongs_to :user`
- index on `[platform, user_id], unique: true`

## `achievements`
| column name     |  data type |  details                |   
|-----------------|------------|-------------------------|
|`id`             |bigint      |not null, primary key    |  
|`user_id`        |bigint      |not null, indexed, foreign key| 
|`title`          |string      |not null, primary key    |  

- `belongs_to :user`
