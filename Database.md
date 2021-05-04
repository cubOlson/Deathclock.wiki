![Database Schema](https://github.com/cubOlson/Deathclock/blob/main/react-app/DeathClock%20DB%201.png)

## Users

| var | description |
| ---- | ---- |
| id | integer, primary key |
| username | varchar, unique, not null |
| hashedPassword | varchar, not null |
| imageUrl | varchar |
| bio | varchar |

## Clocks 

| var | description |
| ---- | ---- |
| id | integer, primary key |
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

## Supplies

| var | description |
| ---- | ---- |
| id | integer, primary key |
| clockId | integer, foreignkey |
| food | varchar |
| water | varchar |
| temp | varchar |
| shelter | varchar |
| tools | varchar |



