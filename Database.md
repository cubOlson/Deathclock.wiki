![Database Schema](https://github.com/cubOlson/Deathclock/blob/main/react-app/DeathClock%20DB%201.png)

## Users

| var | description |
| ---- | ---- |
| id | integer, primary key |
| username | varchar, unique, not null |
| hashedPassword | varchar, not null |
| imageUrl | varchar |
| bio | varchar |

