## Deploying and AWS Setup

We recommend hosting Encapsulate on [AWS Lightsail](https://lightsail.aws.amazon.com/) or [AWS EC2](https://aws.amazon.com/pm/ec2) for a low and fixed cost. 

There are instructions for creating a [lightsail instance](#Creating-a-Lightsail-instance).

There are also instructions for creating an [EC2 instance](#Creating-an-EC2-instance).

### Creating a Lightsail instance

1. Head over to [AWS Lightsail](https://lightsail.aws.amazon.com/)
2. Click "Create instance" to make a new host
3. Make sure the "Instance location" is set to **Sydney** (`ap-southeast-2`)
4. Pick **Linux/Unix** for the "Select a platform"
5. Choose Ubuntu at the latest LTS (Long Term Support) version, at the time of writing this documentation, this is `24.04 LTS`
6. Create or use an appropriate SSH key, e.g. `encapsulate_staging`, use a different format if this is for a different deployment. 

<img width="810" alt="Screenshot 2025-04-15 at 7 56 54 PM" src="https://github.com/user-attachments/assets/f4bfb3a6-4bac-46e7-9529-fbb123d9ba2a" />

7. To cut costs, under "Choose your instance plan", choose IPv6-only, the **$3.5 USD** base plan is sufficient. 
8. Name the instance something relevant such as `encapsulate-staging`
9. **Create instance**

### Creating an EC2 instance

**I highly recommend setting up an EC2 instance despite this being a lengthier process. **

1. Head over to the [EC2 section on AWS](https://aws.amazon.com/pm/ec2)
2. Ensure that you are in the "**Asia Pacific (Sydney)**" server, this should be `ap-southeast-2`.
3. Click "**Launch instance**"
4. Enter a good name, such as `Encapsulate Production`
5. Select **Ubuntu** as the OS Image under "**Quick Start**"
6. For instance type, we recommend `t3a.medium` which has a decent low cost and good specifications to host the application
7. Select a key pair (either an existing one), or a new one. 

<img width="924" alt="Screenshot 2025-04-16 at 7 35 36 PM" src="https://github.com/user-attachments/assets/1a33c70a-82f4-4f6e-a13f-c2bc148a9d08" />

## Staging

Our staging is automatically deployed with Actions whenever a pull request is merged to `main`, via our [CD pipeline](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/actions/workflows/cd-pipeline.yml). 

Alternatively, you may manually deploy it in the [Actions tab](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/actions) and run the workflow:

> [!NOTE] 
> Make sure you're running it on the `staging` environment

<img width="300" alt="Screenshot 2025-04-16 at 7 24 22 PM" src="https://github.com/user-attachments/assets/23f55c9a-933b-487c-8bbc-aabffbc249d1" />

## Production

This is planned at a later date. 

## Secrets

> [!NOTE]
> Please update the environment variables whenever the variables are changed. Also note that the variables in that file are for the repository, and not for actions. Other environment variables should be documented separately below. 
> Please also update the CD-pipeline with any new secrets as those need to be deployed as well. 

We have a variety of secrets in our repository. Take a look at our [environments namespace](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/blob/main/environment.d.ts).

As for other secrets for deployment, they're listed below:

`EC2_SSH_KEY` - The contents of the `.pem` file that you downloaded from Amazon EC2 / Lightsail
`EC2_HOST` - The IP address (needs to be IPv4) of the instance used to host
`EC2_USERNAME` - The username, should be `root`

### Action secrets

`DISCORD_WEBHOOK_URL`: We have a web hook for notifications, to change this, head to Settings -> Secrets and variables -> Actions. 

