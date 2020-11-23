# Postgres Database Schema

### `users`

***
| Column Name | Data Type | Details |
| :---         |     :---      |          :--- |
|  `id`  | integer | not null, primary key    |
|  `email`  | string       | not null, indexed, unique   |
|  `username`  | string       | not null, indexed, unique   |
|  `password_digest`  | string       | not null  |
|  `session_token`  | string       | not null, indexed, unique   |
|   `first_notebook_id`  | integer |    |

|  `created_at`  | datetime       | not null   |
|  `updated_at`  | datetime       | not null   |

* index on `email, unique: true`
* index on `username, unique: true`
* index on `session_token, unique: true`

***
### `notes`

***
| Column Name | Data Type | Details |
| :---         |     :---      |          :--- |
|  `id`  | integer | not null, primary key    |
|  `body`  | string       | not null   |
|  `title`  | string       | not null  |
|  `notebook_id`  | integer | not null  |
|  `user_id`  | integer | not null, foreign key  |
|  `created_at`  | datetime       | not null   |
|  `updated_at`  | datetime       | not null   |

* `notebook_id` references `notebooks`

### `notebooks`

***
| Column Name | Data Type | Details |
| :---         |     :---      |          :--- |
|  `id`  | integer | not null, primary key    |
|  `title`  | string       | not null   |
|  `user_id`  | integer | not null, foreign key  |
|  `created_at`  | datetime       | not null   |
|  `updated_at`  | datetime       | not null   |

* `user_id` references `users`


### `tags`

***
| Column Name | Data Type | Details |
| :---         |     :---      |          :--- |
|  `id`  | integer | not null, primary key    |
|  `name`  | string       | not null, indexed, unique   |
|  `user_id`  | integer | not null, foreign key  |
|  `created_at`  | datetime       | not null   |
|  `updated_at`  | datetime       | not null   |

* `user_id` references `users`
* index on `name, unique: true`


### `note_tags`
| Column Name | Data Type | Details |
| :---         |     :---      |          :--- |
|  `id`  | integer | not null, primary key    |
|  `tag_id`  | integer | not null, foreign key  |
|  `note_id`  | integer | not null, foreign key  |
|  `created_at`  | datetime       | not null   |
|  `updated_at`  | datetime       | not null   |

* `tag_id` references `tags`
* `note_id` references `notes`

