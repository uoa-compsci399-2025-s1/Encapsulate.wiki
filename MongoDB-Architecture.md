We use [MongoDB](https://www.mongodb.com) to manage our database.

Refer to the following [link](https://payloadcms.com/docs/configuration/collections) for writing Payload CMS Collections.

Take a look at [Payload Relationship](https://payloadcms.com/docs/fields/relationship) to see how relationships can work between different collections. 

## `user` collection

| Field             | Type                   | Example Value     |
|-------------------|------------------------|-------------------|
| id                | string                 |                   |
| firstName         | string                 | John              |
| lastName          | string                 | Doe               |
| email             | string                 | johndoe@gmail.com |
| password          | string                 |                   |
| role              | client\|admin\|student | member            |
| image             | Media                  |                   |
