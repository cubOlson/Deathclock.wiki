![Db image](https://github.com/cubOlson/Deathclock/blob/main/react-app/DeathClock%20DB%201.png)

## Users

| var | description |
| ---- | ---- |
| id | integer, primary key |
| username | varchar, unique, not null |
| hashedPassword | varchar, not null |
| imageUrl | varchar |
| bio | varchar |

## User Follows

| var | description |
| ---- | ---- |
| id | integer, primary key |
| thisUser | integer, not null, foreignKey |
| followsUser | integer, not null, foreignKey |

("thisUser" and "followsUser" reference Users.id)

## Clocks 

| var | description |
| ---- | ---- |
| id | integer, primary key |
| userId | integer, foreignKey |
| title | varchar, not null |
| description | varchar, not null |
| danger | integer, not null |
| startTime | date, not null |
| endTime | date, not null |
| address | varchar |
| startLat | float |
| startLong | float |
| endLat | float |
| endLong | float |

("userId" references User.id)

## Supplies

| var | description |
| ---- | ---- |
| id | integer, primary key |
| clockId | integer, foreignKey |
| food | varchar |
| water | varchar |
| temp | varchar |
| shelter | varchar |
| tools | varchar |

("clockId" references Clocks.id)

## Tags
(For easy identification of common risks associated with the activity)

| var | description |
| ---- | ---- |
| id | integer, primary key |
| name | varchar, not null |
|description | varchar, not null |
| imageUrl | varchar, not null |

## TagJoin
| var | description |
| ---- | ---- |
| id | integer, primary key |
| clockId | integer, not null, foreignKey |
| tagId | integer, not null, foreignKey |

("clockId" references Clocks.id)
("tagId" references Tags.id)




