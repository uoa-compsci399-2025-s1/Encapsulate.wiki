We use [MongoDB](https://www.mongodb.com) to manage our database.

Refer to the following [link](https://payloadcms.com/docs/configuration/collections) for writing Payload CMS Collections.

Take a look at [Payload Relationship](https://payloadcms.com/docs/fields/relationship) to see how relationships can work between different collections. 

## `User` collection

| Field             | Type                   | Description                 | Example Value     |
|-------------------|------------------------|-----------------------------|-------------------|
| id                | string                 | The MongoDB doc ID          |                   |
| firstName         | string                 | The first name of the user  | John              |
| lastName          | string                 | The last name of the user   | Doe               |
| email             | string                 | The email of the user       | johndoe@gmail.com |
| password          | string                 | The password of the user    |                   |
| role              | admin\|client\|student | The role of the user        | student           |
| image?            | Media                  | Optional profile image      |                   |

### `ClientAdditionalInfo`

Note that this is an extension of the `User` collection, this collection only applies towards users that have the `client` role. 

| Field             | Type                   | Description                            | Example Value        |
|-------------------|------------------------|----------------------------------------|----------------------|
| id                | string                 | The MongoDB doc ID                     |                      |
| client            | User                   | The client relation                    |                      |
| introduction      | string                 | An introduction for the client         | Hello, i'm Jeffery.  |
| affiliation       | string                 | A possible affiliation for the client  | Jeffery LTD.         |

## `Authentication` collection

| Field                    | Type      | Description                                  | Example Value                 |
|--------------------------|-----------|----------------------------------------------|-------------------------------|
| id                       | string    | The document ID                              |                               |
| email                    | string    | The user email that's related to this auth   | jeffery@gmail.com             |
| type                     | string    | The type of authentication used              | oauth                         |
| provider                 | string    | The provider of the authentication used      | google                        |
| providerAccountId        | string    | The google account id                        |                               |
| refreshToken?            | string    | The refresh token of the user authentication |                               |
| accessToken              | string    | The access token of the user authentication  |                               |
| expiresAt                | number    | The expiration time of the access token      |                               |
| tokenType?               | string    | The type of token                            |                               |
| scope                    | string    | The scope of the token                       |                               |
| idToken                  | string    | The id token of the user authentication      |                               |

## `Semester` collection

| Field             | Type                   | Description                                  | Example Value              |
|-------------------|------------------------|----------------------------------------------|----------------------------|
| id                | string                 | The MongoDB doc ID                           |                            |
| name              | string                 | The semester name                            | Semester 2, 2024           |
| projects          | SemesterProject[]      | The list of projects in the current semester |                            |
| deadline          | timestamp              | Latest time for project submissions          | 1 January 1970 at 00:00:00 |
| startDate         | timestamp              | The actual start date of a semester          | 1 January 1970 at 00:00:00 |
| endDate           | timestamp              | The actual end date of a semester            | 1 January 1970 at 00:00:00 |

## `Project` collection

| Field             | Type                        | Description                                  | Example Value              |
|-------------------|-----------------------------|----------------------------------------------|----------------------------|
| id                | string                      | The MongoDB doc ID                           |                            |
| name              | string                      | The project name                             | A very cool project        |
| client            | User[]                      | The project clients                          |                            |
| description       | string                      | The description of the project               | asdssdasdasdaas            |
| attachments?      | Attachment[]                | Project attachments, limit of 5              |                            |
| deadline?         | timestamp                   | Latest date to publish this project          | 1 January 1970 at 00:00:00 |
| timestamp         | timestamp                   | Time this project was created                | 1 January 1970 at 00:00:00 |
| formResponse      | FormResponse                | The relation to the form response            |                            |

## `SemesterProject` collection

| Field             | Type                        | Description                                     | Example Value              |
|-------------------|-----------------------------|-------------------------------------------------|----------------------------|
| id                | string                      | The MongoDB doc ID                              |                            |
| number?           | number                      | The admin assigned project number               | 15                         |
| project           | Project                     | The project this semester project is related to |                            |
| semester          | Semester                    | The semester this project is related to         |                            |
| status            | pending\|accepted\|rejected | The project status                              | pending                    |
| published         | boolean                     | Whether or not the project is published         | false                      |

## `Form` collection

| Field             | Type                      | Description                                  | Example Value              |
|-------------------|---------------------------|----------------------------------------------|----------------------------|
| id                | string                    | The MongoDB doc ID                           |                            |
| name              | string                    | The form name                                | CS Capstone form           |
| description       | string                    | The form description                         | efhuieguishuifdhish        |
| questions         | FormQuestion[]            | The list of form questions                   |                            |

## `FormQuestion` collection

Note that `FormQuestion.order` is in ascending order and 0-based index, i.e. `0` is the first question, `1` is the second...

| Field             | Type                      | Description                                  | Example Value              |
|-------------------|---------------------------|----------------------------------------------|----------------------------|
| id                | string                    | The MongoDB doc ID                           |                            |
| order             | number                    | The question ordering ascending order        | 0                          |
| required          | boolean                   | If the question is required or not           | true                       |
| question          | string                    | The question                                 | How old are you???         |
| description       | string                    | The question description                     | Enter an age, e.g. 18      |

## `FormResponse` collection

`FormResponse` is a collection used to store initial client completed forms. Note that the created project stores this for admin purposes. 

* Note that `QuestionResponse` is not a collection, it is just an `interface`. 

| Field             | Type                      | Description                                  | Example Value              |
|-------------------|---------------------------|----------------------------------------------|----------------------------|
| id                | string                    | The MongoDB doc ID                           |                            |
| name              | string                    | The project name                             | Encapsulate the best       |
| description       | string                    | The project description                      | To make capstone website   |
| clients           | User[]                    | The list of project clients                  |                            |
| questionResponses | QuestionResponse[]        | The list of question responses               |                            |