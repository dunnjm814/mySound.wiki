A database schema for mySound using Sequelize ORM

### Users
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`userName`     |string       |not null, unique          |
|`email`        |string       |not null, unique          |
|`hashPass`     |string       |not null, unique          |

### UserPage
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`userId`       | integer     | not null, foreign key    |
|`profilePic`   | string      | aws                      |
|`bannerPic`     | string      | aws                     |
|`description`  | text         |                         |
|`userTracks`   | integer     | foreign key              |

### Tracks
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`title`        | string      |                          |
|`description`  | text        |                          |
|`awsUrl`       | string      | not null, foreign key (?)|
|`userId`       | integer     | not null, foreign key    |
|`trackImg`     | string      | foreign key (?)          |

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
