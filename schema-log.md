## Users


|  Column Name |  Data Type  |  Schema |
|---|---|---|
|  id | bigint  |  not null, primary key |
|  username |  string | not null , indexed, unique  |
|  email  |  string |  not null, indexed , unique |
|  password_digest |  string | not null  |
| session_token  | string  | not null, indexed, unique  |
|  created_at |  datetime | not null  |
|  updated_at | datetime  |  not null |


## Products


|  Column Name |  Data Type  |  Schema |
|---|---|---|
|  id | bigint  |  not null, primary key |
|  item_name |  string | not null , indexed, unique  |
|  item description |  text | not null |
|  item price  |  integer |  not null |
|  created_at |  datetime | not null  |
|  updated_at | datetime  |  not null |

## Cart


|  Column Name |  Data Type  |  Schema |
|---|---|---|
|  id | bigint  |  not null, primary key |
|  user_id |  integer | not null , indexed , unique |
|  product_id |  integer | not null , indexed |
|  quantity |  integer |  not null |
|  created_at |  datetime | not null  |
|  updated_at | datetime  |  not null |

## Reviews


|  Column Name |  Data Type  |  Schema |
|---|---|---|
|  id | bigint  |  not null, primary key |
|  body | text |  not null, indexed  |
|  user_id |  bigint | not null , indexed, foreign key  |
|  product_id | integer |  not null, indexed , foreign key |
|  created_at |  datetime | not null  |
|  updated_at | datetime  |  not null |


