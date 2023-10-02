# Postgres Database Schema

## `users`

| column name     |  data type |  details                |   
|-----------------|------------|-------------------------|
|`id`             |bigint      |not null, primary key    |  
|`username`   |string      |not null, indexed, unique|     
|`phone_number`   |string      |not null, indexed, unique|   
|`password_digest`|string      |not null                 | 
|`session_token`  |string      |not null, indexed, unique| 
|`created_at`     |datetime    |not null                 | 
|`updated_at`     |datetime    |not null                 | 

- `has_many :events`
- `has_many :rsvps`
- `has_many :comments`

## `events`
| column name     |  data type |  details                |   
|-----------------|------------|-------------------------|
|`id`             |bigint      |not null, primary key    |    
|`description`    |string      |not null                 |
|`location`       |string      |not null                 |    
|`date`           |datetime    |not null                 | 
|`time`           |datetime    |not null                 | 
|`author_id`      |bigint      |not null, indexed, foreign key| 
|`created_at`     |datetime    |not null                 | 
|`updated_at`     |datetime    |not null                 | 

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

- `belongs_to :user`
- `belongs_to :event`

## `comments`
| column name     |  data type |  details                |   
|-----------------|------------|-------------------------|
|`id`             |bigint      |not null, primary key    |    
|`body`           |string      |not null                 |
|`user_id`        |bigint      |not null, indexed, foreign key| 
|`event_id`       |bigint      |not null, indexed, foreign key| 
|`created_at`     |datetime    |not null                 | 
|`updated_at`     |datetime    |not null                 | 

- `belongs_to :user`
- `belongs_to :event`