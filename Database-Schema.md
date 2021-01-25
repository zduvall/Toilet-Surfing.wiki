Schema for PostgresQL using Sequelize ORM

![Toilet Surfing Database Schema](https://drive.google.com/uc?export=view&id=1gTHUZdVfXqeJ7hyVz2I6cH_mZJh1KcMS)

## Users

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | int            | not null, primary key              |
| username       | string         | not null, unique, 30 chars or less |
| email          | string         | not null, unique, 255 chars or less|
| hashedPassword | string         | not null, STRING.BINARY            |
| createdAt      | datetime       | not null                           |
| updatedAt      | datetime       | not null                           |

### Model Associations:
* Sequelize `User` `hasMany` `models.Review`, `foreignKey: 'reviewerId'`
* Sequelize `User` `hasMany` `models.Bathroom`, `foreignKey: 'bathroomOwnerId'`
* Sequelize `User` `belongsToMany` `models.Bathroom` through `UserBookBathroom` join table, `otherKey: 'bathroomId'`, `foreignKey: 'userId'` as `userBookBathrooms`
* Sequelize `User` `belongsToMany` `models.Bathroom` through `UserFavBathroom` join table, `otherKey: 'bathroomId'`, `foreignKey: 'userId'` as `userFavBathrooms`
* Sequelize `User` `belongsToMany` `models.Bathroom` through `Review` join table, `otherKey: 'bathroomId'`, `foreignKey: 'reviewerId'` as `UserReviewBathrooms`
### Other details
* `hashedPassword` - type of STRING.BINARY in sequelize

## Bathrooms 
|   Attribute Name   | Attribute Type |            Constraints           |
|:------------------:|:--------------:|:--------------------------------:|
| id                 | int            | not null, primary key            |
| bathroomOwnerId    | int            | not null, references Users table |
| name               | STRING(50)     | not null, unique                 |
| description        | STRING(1000)   |                                  |
| picture            | STRING(2083)   |                                  |
| streetNumber       | STRING(255)    | not null                         |
| route              | STRING(255)    | not null                         |
| locality           | STRING(255)    | not null                         |
| administrativeArea | STRING(255)    | not null                         |
| postalCode         | STRING(15)     | not null                         |
| country            | STRING(255)    | not null                         |
| createdAt          | datetime       | not null                         |
| updatedAt          | datetime       | not null                         |

### Model Associations:
* Sequelize `Bathroom` `belongsTo` `models.User`, `foreignKey: 'bathroomOwnerId'`
* Sequelize `Bathroom` `hasMany` `models.Review`, , `foreignKey: 'bathroomId'`

* Sequelize `Bathroom` `belongsToMany` `models.User` through `UserBookBathroom` join table, `otherKey: 'userId'`, `foreignKey: 'bathroomId'` as `userBookBathrooms`
* Sequelize `Bathroom` `belongsToMany` `models.User` through `UserFavBathroom` join table, `otherKey: 'userId'`, `foreignKey: 'bathroomId'` as `userFavBathrooms`
* Sequelize `Bathroom` `belongsToMany` `models.User` through `Review` join table, `otherKey: 'reviewerId'`, `foreignKey: 'bathroomId'` as `UserReviewBathrooms`

### Other details
* `picture` is a URL connected to AWS

## UserBookBathrooms

| Attribute Name | Attribute Type |         Constraints        |
|:--------------:|:--------------:|:--------------------------:|
| id             | int            | not null, primary key      |
| userId         | int            | references Users table     |
| bathroomId     | int            | references Bathrooms table |
| dateTime       | DATE           | not null                   |
| timeLength     | INT            | not null                   |
| createdAt      | datetime       | not null                   |
| updatedAt      | datetime       | not null                   |

### Model Associations
* This is a `User` - `Bathroom` join table, associations are taken care of in those two tables

### Other details
* This join table will keep track of users booking bathrooms
* `dateTime` represents the time a booking starts
* `timeLength` will be stored as an integer representing 15-minute increments

## UserFavBathrooms 

| Attribute Name | Attribute Type |         Constraints        |
|:--------------:|:--------------:|:--------------------------:|
| id             | int            | not null, primary key      |
| userId         | int            | references Users table     |
| bathroomId     | int            | references Bathrooms table |
| createdAt      | datetime       | not null                   |
| updatedAt      | datetime       | not null                   |

### Model Associations
* This is a `User` - `Bathroom` join table, associations are taken care of in those two tables

### Other details
* This join table will keep track of users favoriting bathrooms
* If it exists, that means the bathroom is favorited

## Reviews

| Attribute Name | Attribute Type |         Constraints        |
|:--------------:|:--------------:|:--------------------------:|
| id             | int            | not null, primary key      |
| reviewerId     | int            | references Users table     |
| bathroomId     | int            | references Bathrooms table |
| reviewText     | STRING(1000)   | not null                   |
| cleanliness    | INT            | not null, 1 - 5            |
| atmosphere     | INT            | not null, 1 - 5            |
| privacy        | INT            | not null, 1 - 5            |
| createdAt      | datetime       | not null                   |
| updatedAt      | datetime       | not null                   |

### Model Associations:
* Sequelize `Review` `belongsTo` `models.User`
* Sequelize `Review` `belongsTo` `models.Bathroom`

### Other details
* `cleanliness`, `atmosphere`, and `privacy` will be range elements from 1 to 5 