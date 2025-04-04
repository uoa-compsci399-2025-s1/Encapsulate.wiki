We use [MongoDB](https://www.mongodb.com) to manage our database.

Refer to the following [link](https://payloadcms.com/docs/configuration/collections) for writing Payload CMS Collections.

Take a look at [Payload Relationship](https://payloadcms.com/docs/fields/relationship) to see how relationships can work between different collections. 

## `user` collection

| Field             | Type                   | Description                 | Example Value     |
|-------------------|------------------------|-----------------------------|-------------------|
| id                | string                 | The MongoDB doc ID          |                   |
| firstName         | string                 | The first name of the user  | John              |
| lastName          | string                 | The last name of the user   | Doe               |
| email             | string                 | The email of the user       | johndoe@gmail.com |
| password          | string                 | The password of the user    |                   |
| role              | admin\|client\|student | The role of the user        | student           |
| image             | Media                  | Optional profile image      |                   |
