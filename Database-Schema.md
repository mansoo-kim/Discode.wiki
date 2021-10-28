### `users`
|Column Name|Data Type|Details|
|---|---|---|
|**`id`** |  integer | not null, primary key  |
|**`username`** |  string | not null, indexed, unique  |
|**`email`** | string | not null, unique |
|**`dob`** | date | not null|
|**`password_digest`** | string | not null |
| **`session_token`** | string | not null, indexed, unique |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |

### `conversations`
|Column Name|Data Type|Details|
|---|---|---|
| **`id`** | integer | not null, primary key |
| **`name`** | string |  |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |

### `servers`
|Column Name|Data Type|Details|
|---|---|---|
| **`id`** | integer | not null, primary key |
| **`owner_id`** | integer | not null, indexed, foreign key |
| **`name`** | string | not null, indexed |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |
- `owner_id` references `users` table

### `channels`
|Column Name|Data Type|Details|
|---|---|---|
| **`id`** | integer | not null, primary key |
| **`server_id`** | integer | not null, indexed, foreign key |
| **`name`** | string | not null |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |
- `server_id` references `servers` table

### `memberships`
|Column Name|Data Type|Details|
|---|---|---|
| **`id`** | integer | not null, primary key |
| **`user_id`** | integer | not null, indexed, foreign key |
| **`joinable_type`** | string | not null, indexed |
| **`joinable_id`** | integer | not null, indexed, foreign key |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |

- `joinable_type` are servers, channels, and conversations (direct messages)
- `joinable_id` references `servers`, `channels`, or `conversations` tables
- `user_id` references `users` table
- index on `[:joinable_type, :joinable_id, :user_id]`
- index on `[:user_id, :joinable_type]`

### `friendships`
|Column Name|Data Type|Details|
|---|---|---|
| **`id`** | integer | not null, primary key |
| **`user1_id`** | integer | not null, indexed, foreign key |
| **`user2_id`** | integer | not null, indexed, foreign key |
| **`status`** | integer | not null |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |
- `user1_id` and `user2_id` reference `users` table
- index on `[:user1_id, :user2_id]`

### `messages`
|Column Name|Data Type|Details|
|---|---|---|
| **`id`** | integer | not null, primary key |
| **`user_id`** | integer  | not null, indexed, foreign key |
| **`body`** | text | not null |
| **`messageable_type`** | string | not null, indexed |
| **`messageable_id`** | integer | not null, indexed, foreign key |
| **`created_at`** | datetime | not null |
| **`updated_at`** | datetime | not null |

- `messageable_type` are channels and conversations (direct messages)
- `messageable_id` references `channels` or `conversations` tables
- `user_id` references `users` table
- index on `[:messageable_type, :messageable_id, :user_id]`