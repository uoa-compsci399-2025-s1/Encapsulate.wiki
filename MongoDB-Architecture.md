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
| image             | Media                  | Optional profile image      |                   |

## `Semester` collection

| Field             | Type                   | Description                                  | Example Value              |
|-------------------|------------------------|----------------------------------------------|----------------------------|
| id                | string                 | The MongoDB doc ID                           |                            |
| name              | string                 | The semester name                            | Semester 2, 2024           |
| projects          | Project[]              | The list of projects in the current semester |                            |
| deadline          | timestamp              | Latest time for project submissions          | 1 January 1970 at 00:00:00 |
| startDate         | timestamp              | The actual start date of a semester          | 1 January 1970 at 00:00:00 |
| endDate           | timestamp              | The actual end date of a semester            | 1 January 1970 at 00:00:00 |

## `Project` collection

| Field             | Type                      | Description                                  | Example Value              |
|-------------------|---------------------------|----------------------------------------------|----------------------------|
| id                | string                    | The MongoDB doc ID                           |                            |
| number            | number                    | The admin assigned project number            | 15                         |
| name              | string                    | The project name                             | A very cool project        |
| client            | User[]                    | The project clients                          |                            |
| description       | string                    | The description of the project               | asdssdasdasdaas            |
| attachments       | Attachment[]              | Project attachments, limit of 5              |                            |
| status            | pending\|accepted\|rejected | The project status                           | pending                    |
| semester          | Semester                  | The semester this project is related to      |                            |
| published         | boolean                   | Whether or not the project is published      | false                      |
| deadline          | timestamp                 | Latest date to publish this project          | 1 January 1970 at 00:00:00 |
| timestamp         | timestamp                 | Time this project was created                | 1 January 1970 at 00:00:00 |
| formResponse      | FormResponse              | The relation to the form response            |                            |

## `Form` collection

| Field             | Type                      | Description                                  | Example Value              |
|-------------------|---------------------------|----------------------------------------------|----------------------------|
| id                | string                    | The MongoDB doc ID                           |                            |
| name              | string                    | The project name                             | Encapsulate the best       |
| client            | User[]                    | The list of project client                   |                            |
| questions         | Question[]                | The list of form questions                   |                            |

## `FormResponse` collection

| Field             | Type                      | Description                                  | Example Value              |
|-------------------|---------------------------|----------------------------------------------|----------------------------|
| id                | string                    | The MongoDB doc ID                           |                            |
| questionResponses | QuestionResponse[]        | The list of question responses               |                            |

## `Question` collection

| Field             | Type                      | Description                                  | Example Value              |
|-------------------|---------------------------|----------------------------------------------|----------------------------|
| id                | string                    | The MongoDB doc ID                           |                            |
| description       | string                    | The question                                 | How old are you???         |

## `QuestionResponse` collection

| Field             | Type                      | Description                                  | Example Value              |
|-------------------|---------------------------|----------------------------------------------|----------------------------|
| id                | string                    | The MongoDB doc ID                           |                            |
| response          | string                    | The question response                        | assagdfihdfudhf            |
| question          | Question                  | The relation to the question                 |                            |