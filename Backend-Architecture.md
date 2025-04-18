We are using PayloadCMS to manage the content of the website, as well as define the shape of our data. This takes away a lot of the hard work that is put into setting up a database and API. You will have to familiarise yourself with how to use [Payload's API](https://payloadcms.com/docs/local-api/overview).

Our database is hosted with [MongoDB](https://www.mongodb.com) although we have plans to move this to an [AWS EC2 Instance](https://aws.amazon.com). 

* [Payload CMS](https://payloadcms.com/)
  * [Payloads Local API](https://payloadcms.com/docs/local-api/)
  * [Payload Collections](https://payloadcms.com/docs/configuration/collections)
* [Vitest](https://vitest.dev/)

Since our repository has both the `client` and `server` all in the same `src` folder, this indicates we will have to focus on the following as backend developers:

* `data-layer` - stores the adapters, collections, services
  * `adapters`: this is what connects us to the database, in this case, Payload
  * `collections`: the Payload local api models of our data
  * `services`: `classes` that directly interact with our database, our API endpoints consume these services
* `business-layer` - stores access and security. 
  * `access`: essentially our Payload local API middleware, controls CRUD access to the Payload API
  * `security`: this will be where we implement our proper middleware that restricts all the API endpoints
* `test-config` - stores our mocks and any additional logic that aids our tests
  * `mocks`: objects that store mocked data so we don't need to copy and paste structures