A database schema for mySound using Sequelize ORM

### Users
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`userName`     |string       |not null, unique          |
|`email`        |string       |not null, unique          |
|`hashPass`     |string       |not null, unique          |
|`profilePic`   | string      | aws                      |
|`bannerPic`    | string      | aws                      |
|`description`  | text        |                          |


### Tracks
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`title`        | string      |                          |
|`description`  | text        |                          |
|`source`       | string      | not null                 |
|`userId`       | integer     | not null, foreign key    |
|`trackImg`     | string      | foreign key (?)          |
|`private`      | boolean     | not null                 |
|`length`       | integer     | not null                 |

### Feedback
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`userId`       | integer     | not null, foreign key    |
|`trackId`      | integer     | not null, foreign key    |
|`feedback`     | text        |                          |

### REMIX!
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`listTitle`    | string      |                          |
|`trackId`      | integer     | not null, foreign key    |
|`userId`       | integer     | not null, foreign key    |
