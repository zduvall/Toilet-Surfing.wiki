Schema for PostgresQL using Sequelize ORM

![Toilet Surfing Database Schema](https://drive.google.com/uc?export=view&id=1TDGTklyu1SFp0DcDedahh3zMASgwwHJF)

DB Schema can also be viewed [here](https://drive.google.com/file/d/1TDGTklyu1SFp0DcDedahh3zMASgwwHJF/view?usp=sharing).

## Users

| Attribute Name | Attribute Type |             Constraints            |
|:--------------:|:--------------:|:----------------------------------:|
| id             | INT            | not null, primary key              |
| username       | STRING         | not null, unique, 30 chars or less |
| email          | STRING         | not null, unique, 255 chars or less|
| hashedPassword | STRING         | not null, STRING.BINARY            |
| createdAt      | DATETIME       | not null                           |
| updatedAt      | DATETIME       | not null                           |

### Model Associations:
* Sequelize `User` `hasMany` `models.Review`, `foreignKey: 'reviewerId'`
* Sequelize `User` `hasMany` `models.Bathroom`, `foreignKey: 'bathroomOwnerId'`
* Sequelize `User` `belongsToMany` `models.Bathroom` through `UserBookBathroom` join table, `otherKey: 'bathroomId'`, `foreignKey: 'userId'` as `userBookBathrooms`
* Sequelize `User` `belongsToMany` `models.Bathroom` through `UserFavBathroom` join table, `otherKey: 'bathroomId'`, `foreignKey: 'userId'` as `userFavBathrooms`
* Sequelize `User` `belongsToMany` `models.Bathroom` through `Review` join table, `otherKey: 'bathroomId'`, `foreignKey: 'reviewerId'` as `UserReviewBathrooms`
### Other details
* `hashedPassword` - type of STRING.BINARY in sequelize

## Bathrooms 
|   Attribute Name   | Attribute Type |            Constraints            |
|:------------------:|:--------------:|:---------------------------------:|
| id                 | INT            | not null, primary key             |
| bathroomOwnerId    | INT            | not null, references Users table  |
| name               | STRING         | not null, unique, 4 - 50 chars    |
| description        | STRING         | not null, 20 - 200 chars          |
| imageUrl           | STRING         | not null, 2083 chars or less      |
| price              | DECIMAL        | not null, 3 before & 2 after dec  |
| streetNumber       | STRING         | not null, 255 chars or less       |
| route              | STRING         | not null, 255 chars or less       |
| locality           | STRING         | not null, 255 chars or less       |
| administrativeArea | STRING         | not null, 255 chars or less       |
| postalCode         | STRING         | not null, 15 chars or less        |
| country            | STRING         | not null, 255 chars or less       |
| lat                | DECIMAL        | not null, 3 before & 8 after dec  |
| lng                | DECIMAL        | not null, 3 before & 8 after dec  |
| createdAt          | DATETIME       | not null                          |
| updatedAt          | DATETIME       | not null                          |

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
| id             | INT            | not null, primary key      |
| userId         | INT            | references Users table     |
| bathroomId     | INT            | references Bathrooms table |
| dateTime       | DATE           | not null                   |
| timeLength     | INT            | not null, 1 - 16           |
| createdAt      | DATETIME       | not null                   |
| updatedAt      | DATETIME       | not null                   |

### Model Associations
* This is a `User` - `Bathroom` join table, associations are taken care of in those two tables

### Other details
* This join table will keep track of users booking bathrooms
* `dateTime` represents the time a booking starts
* `timeLength` will be stored as an integer representing 15-minute increments, must be between 1 and 16

## UserFavBathrooms 

| Attribute Name | Attribute Type |         Constraints        |
|:--------------:|:--------------:|:--------------------------:|
| id             | INT            | not null, primary key      |
| userId         | INT            | references Users table     |
| bathroomId     | INT            | references Bathrooms table |
| createdAt      | DATETIME       | not null                   |
| updatedAt      | DATETIME       | not null                   |

### Model Associations
* This is a `User` - `Bathroom` join table, associations are taken care of in those two tables

### Other details
* This join table will keep track of users favoriting bathrooms
* If it exists, that means the bathroom is favorited

## Reviews

| Attribute Name | Attribute Type |         Constraints         |
|:--------------:|:--------------:|:---------------------------:|
| id             | INT            | not null, primary key       |
| reviewerId     | INT            | references Users table      |
| bathroomId     | INT            | references Bathrooms table  |
| reviewText     | STRING         | not null, 200 chars or less|
| cleanliness    | INT            | not null, 1 - 5             |
| atmosphere     | INT            | not null, 1 - 5             |
| privacy        | INT            | not null, 1 - 5             |
| ownerQuality   | INT            | not null, 1 - 5             |
| createdAt      | DATETIME       | not null                    |
| updatedAt      | DATETIME       | not null                    |

### Model Associations:
* Sequelize `Review` `belongsTo` `models.User`
* Sequelize `Review` `belongsTo` `models.Bathroom`

### Other details
* `cleanliness`, `atmosphere`, and `privacy` will be range elements from 1 to 5 

## Messages
| Attribute Name | Attribute Type |         Constraints         |
|:--------------:|:--------------:|:---------------------------:|
| id             | INT            | not null, primary key       |
| senderId       | INT            | references Users table      |
| receiverId     | INT            | references Users table      |
| message        | STRING         | not null, 200 chars or less|
| createdAt      | DATETIME       | not null                    |
| updatedAt      | DATETIME       | not null                    |

### Model Associations:
* Sequelize `Message` `belongsTo` `models.User` as `sender`
* Sequelize `Message` `belongsTo` `models.User` as `receiver`