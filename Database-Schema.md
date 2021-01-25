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
* Sequelize `User` `belongsToMany` `models.Bathroom` through `Review` join table, `otherKey: 'treeId'`, `foreignKey: 'reviewerId'` as `UserReviewBathrooms`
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

* Sequelize `Bathroom` `belongsToMany` `models.User` through `UserBookBathroom` join table, `otherKey: 'bathroomId'`, `foreignKey: 'userId'` as `userBookBathrooms`
* Sequelize `User` `belongsToMany` `models.Bathroom` through `UserFavBathroom` join table, `otherKey: 'bathroomId'`, `foreignKey: 'userId'` as `userFavBathrooms`
* Sequelize `User` `belongsToMany` `models.Bathroom` through `Review` join table, `otherKey: 'treeId'`, `foreignKey: 'reviewerId'` as `UserReviewBathrooms`

* Sequelize `Bathroom` `belongsToMany` `models.User` through `ForestConnection` join table, `otherKey: 'userId'`, `foreignKey: 'treeId'` as `forestUsers`
* Sequelize `Tree` `belongsToMany` `models.User` through `Review` join table, `otherKey: 'reviewerId'`, `foreignKey: 'treeId'` as `reviewAuthors`

### Other details
* `cityState` is for the city and/or state the tree is in (or closest city and/or state)
* `detLocation` is for a detailed description of where it is
* `avgDifficulty` frontend representations: easy, medium, hard, danger
* `avgFunFactor` frontend representations: boring, okay, enjoyable, amazing
* `avgViewFromTop` frontend representations: dull, good, great, mesmerizing
* `coordinates` is a stretch goal

## ForestConnections 

| Attribute Name | Attribute Type |            Constraints           |
|:--------------:|:--------------:|:--------------------------------:|
| id             | int            | not null, primary key            |
| climbStatus    | boolean        | not null                         |
| favStatus      | boolean        | not null, defaults false         |
| userId         | int            | not null, references Users table |
| treeId         | int            | not null, references Trees table |
| createdAt      | datetime       | not null                         |
| updatedAt      | datetime       | not null                         |

### Model Associations
* This is the `User` - `Tree` join table, associations are taken care of in those associations

### Other details
* `climbStatus` frontend representations: `true` = "climbed", `false` = "want to climb"
* Stretch goal: `favStatus` is available to toggle after a tree is in your forest
  * Frontend representations: `true` = "favorite", false = "no indication"

## Reviews

| Attribute Name | Attribute Type |            Constraints           |
|:--------------:|:--------------:|:--------------------------------:|
| id             | int            | not null, primary key            |
| reviewText     | text           |                                  |
| treeId         | int            | not null, references Trees table |
| reviewerId     | int            | not null, references Users table |
| difficulty     | int            | not null, 1 - 4                  |
| funFactor      | int            | not null, 1 - 4                  |
| viewFromTop    | int            | not null, 1 - 4                  |
| createdAt      | datetime       | not null                         |
| updatedAt      | datetime       | not null                         |

### Model Associations:
* Sequelize `Review` `belongsTo` `models.User`
* Sequelize `Review` `belongsTo` `models.Tree`

### Other details
* `difficulty` frontend representations in form dropdown: easy, medium, hard, danger
* `funFactor` frontend representations in form dropdown: boring, okay, enjoyable, amazing
* `viewFromTop` frontend representations in form dropdown: dull, good, great, mesmerizing