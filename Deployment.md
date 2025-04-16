## Deploying and AWS Setup

We recommend hosting Encapsulate on [AWS Lightsail](https://lightsail.aws.amazon.com/) or [AWS EC2](https://aws.amazon.com/pm/ec2) for a low and fixed cost. 

There are instructions for creating a [lightsail instance](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/wiki/AWS-Deployment#creating-a-lightsail-instance).

There are also instructions for creating an [EC2 instance](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/wiki/AWS-Deployment#creating-an-ec2-instance).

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

