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
  * `middleware`: the folder to store any auth middleware that's used in routes
  * `access`: essentially our Payload local API middleware, controls CRUD access to the Payload API
  * `security`: this will be where we implement our proper middleware that restricts all the API endpoints
* `test-config` - stores our mocks and any additional logic that aids our tests
  * `mocks`: objects that store mocked data so we don't need to copy and paste structures

## Google OAuth Authentication

1. To create a Google OAuth App, you'll need to head over to [Google Cloud Console](https://console.cloud.google.com/).

2. Create a new project or use an existing project.

3. Navigate to `APIs & Services` -> `Credentials` -> `+ Create Credentials` -> `OAuth Client ID`.

4. You'll want to add the following Authorised JavaScript origins:

> [!IMPORTANT]
> These origins depends on if you are setting up for **Staging** or **Production**. As for production, you should **only be** entering the production URL. Same goes for the Authorised redirect URIs. 
> 
> i.e. https://compsci399.com. 

```
http://localhost:3000
http://ec2-0-0-0-0.ap-southeast-2.compute.amazonaws.com:3000
```

5. You'll want to add the following Authorised redirect URIs:
```
http://localhost:3000/api/auth/google/callback
http://ec2-0-0-0-0.ap-southeast-2.compute.amazonaws.com:3000/api/auth/google/callback
```

5. Copy the `Client ID` and `Client Secret`. 

## JWT Authentication

We are using [JWT](https://jwt.io/) which authenticates our users and passes user data alongside any additional information like `ClientAdditionalInfo` or the Google `access_token`. JWT tokens require a `JWT_SECRET` in our `.env` files. You can generate one with this:

```bash
node -e "console.log(crypto.randomBytes(64).toString('hex'))"
```

## Payload Secret

A secure, unguessable string that Payload will use for any encryption workflows - for example, password salt / hashing. You can generate one using the following command:

For staging:

```bash
node -e "console.log(crypto.randomBytes(12).toString('hex'))"
```

For production (a longer string would be recommended):

```bash
node -e "console.log(crypto.randomBytes(32).toString('hex'))"
```