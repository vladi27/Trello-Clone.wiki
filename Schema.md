## Database Schema

### `Users`

| **column name** | **data type** | **details** |
|-------------|-----------|---------|
|     `id`       |   integer        |   not null, primary key     |
|     `email`      |   string        |   not null, indexed, unique      |
|      `username`  |    string       |   not null      |
|     ` password_digest`      |   string        |  not null       |
|      `session_token`       |   string        |    not null, indexed, unique       |
|  `created_at`           |    datetime       |   not null      |
|     `updated_at`        |    datetime       |    not null     |


### `Boards`

| **column name** | **data type** | **details** |
|-------------|-----------|---------|
| `id`         | integer       |   not null, primary key      |
|   `creator_id`         |   integer        |  not null, foreign key, indexed       |
|      `title`       |  string         |     not null    |
|  `created_at`           |    datetime       |   not null      |
|     `updated_at`        |    datetime       |    not null     |


### `Lists`
| **column name** | **data type** | **details** |
|-------------|-----------|---------|
|    `id`       |    integer       |   not null, primary key        |
|      `board_id`       |   integer        |  not null, foreign key, indexed        |
|     `name`        |      string    |  not null       |
|       `user_id`     |   integer        |  not null, foreign key, indexed       |
|  `created_at`           |    datetime       |   not null      |
|     `updated_at`        |    datetime       |    not null     |


### `Cards`

| **column name** | **data type** | **details** |
|-------------|-----------|---------|
| `id`          | integer          |  not null, primary key   |
|   `title`          |   string       |   not null     |
|   `body`          |    string       |   not null      |
|     `list_id`        |      integer     |  not null, foreign key, indexed         |
|   `due_date`          |   datetime        |         |
|   `user_id`          |     integer      |  not null, foreign key, indexed         |
|  `created_at`           |    datetime       |   not null      |
|     `updated_at`        |    datetime       |    not null     |


### `Board Memberships`

| **column name** | **data type** | **details** |
|-------------|-----------|---------|
| `id`         |    integer     |  not null, primary key |
|   `board_id`          |  integer         |   not null, foreign key, indexed       |
|    `user_id`         |     integer      | not null, foreign key, indexed         |
|  `created_at`           |    datetime       |   not null      |
|     `updated_at`        |    datetime       |    not null     |

### `Comments`

| **column name** | **data type** | **details** |
|-------------|-----------|---------|
| `id`          |    integer     |  not null, primary key |
|   `card_id`          |  integer         |   not null, foreign key, indexed       |
|    `user_id`        |     integer      | not null, foreign key, indexed         |
|   `body`       |     string     | not null, foreign        |
|  `created_at`           |    datetime       |   not null      |
|     `updated_at`        |    datetime       |    not null     |


