Schema of the SQLAlchemy database

[[https://github.com/lettemax/petstagram/blob/main/images/gymbnbschema.PNG]]


## `Users`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| username    | string    | not null, unique |
| email       | string    | not null, unique |
| hashedPassword | string | not null |
* unique constraint on `username`
* unique constraint on `email`
* SQLAlchemy `hasMany` `Favorites` association
* SQLAlchemy `hasMany` `Comments` association

## `Items`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| name      | string    | not null |
| priceInC    | integer  | not null |
* `userId` references `Users` table
* SQLAlchemy `hasMany` `Flips` association

## `Flips`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| input1Id      | integer    | not null, foreign key |
| input1Quantity     | integer  | not null |
| input2Id     | integer  | foreign key |
| input2Quantity     | integer  | |
| output1Id     | integer  | not null, foreign key |
| output1Quantity     | integer  | not null |
| cost     | integer  | not null |
| revenue     | integer  | not null |
| trades     | integer  | not null |
| profit     | integer  | not null |

* `input1Id` references `Items` table
* `input2Id` references `Items` table
* `output1Id` references `Items` table
* SQLAlchemy `belongsTo` `Items` association


## `Favorites`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| flipId      | integer    | not null, foreign key |
| userId      | integer    | not null, foreign key |
* `flipId` references `Flips` table
* `userId` references `Users` table
* SQLAlchemy `belongsTo` `Users` association
* SQLAlchemy `belongsTo` `Flips` association

## `Comments`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| flipId      | integer    | not null, foreign key |
| userId      | integer    | not null, foreign key |
| content     | text       | not null |
* `flipId` references `Flips` table
* `userId` references `Users` table
* SQLAlchemy `belongsTo` `Users` association
* SQLAlchemy `belongsTo` `Flips` association

