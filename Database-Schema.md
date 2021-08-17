**# Database Schema**

## Users

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| username      | string        | not null, unique  |
|hashedPassword | string        | not null          |
| email         | string        | not null, unique  |
| profile_img_url | string      |                   |


## Genres

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| name          | string        | not null, unique  |


## Drum Types

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| name          | string        | not null          |


## Kits

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| name          | string        | not null          |
| user_id       | int           | not null, FK      |
| genre_id      | int           | not null, FK      |
| cover_img_url | string        | not null          |
* ```user_id``` references ```users``` table
* ```genre_id``` references ```genres``` table

## Samples

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| name          | string        | not null          |
| drum_type_id  | int           | not null, FK      |
| kit_id        | int           | not null, FK      |
| audio_url     | string        | not null          |
* ```drum_type_id``` references ```drum_types``` table
* ```kit_id``` references ```kits``` table


# **Future Content**

## Reviews

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| kit_id        | int           | not null, FK      |
| user_id       | int           | not null, FK      |
| rating        | int           | not null          |
| review        | text          | not null          |
* ```kit_id``` references ```kits``` table
* ```user_id``` references ```users``` table

## Favorites

| Column name   |   data type   |    details        |
|:-------------:|:-------------:|:-----------------:|
|       id      | int           | PK, not null      |
| user_id       | int           | not null, FK      |
| sample_id     | int           | not null, FK      |
* ```user_id``` references ```users``` table
* ```sample_id``` references ```samples``` table
