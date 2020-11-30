### `users`
***
| **Column name** | **Data type** | **Details** |
| ---------- | ---------- | ----------- |
`id`  | integer | not null, primary key |
`username` | string | unique, indexed | 
`email` | string | not null, unique, indexed |
`password_digest` | string | not null|
`session_token` | string | not null, unique, indexed |
`created_at` | datetime | not null |
`updated_at` | datetime | not null |
* index on username, unique: true, 
* index on email, unique: true, 
* index on session_token, unique: true


### `posts`
`id`  | integer | not null, primary key |
`userId` | string | unique, indexed | 
`title` | string | not null, indexed |
`media` | string | not null |
`tags`  | string | not null |


* index on userId,
* index on title, 

### `boards`
`id`  | integer | not null, primary key |
`userId` | string | unique, indexed | 
`title` | string | not null, indexed |

* index on userId,
* index on title, 

### tags
`id`  | integer | not null, primary key |
`name` | string | not null, indexed |

* index on name, 

### postTags
`postId` | string | unique, indexed | 
`tagId` | string | unique, indexed | 

* index on postId,
* index on tagId, 