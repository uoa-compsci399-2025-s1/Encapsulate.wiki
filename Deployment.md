## Deploying and AWS Setup

We recommend hosting Encapsulate on [AWS Lightsail](https://lightsail.aws.amazon.com/) or [AWS EC2]() for a low and fixed cost. 

## Staging

Our staging is automatically deployed with Actions whenever a pull request is merged to `main`, via our [CD pipeline](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/actions/workflows/cd-pipeline.yml). 

Alternatively, you may manually deploy it in the [Actions tab](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/actions) and run the workflow:

> [!NOTE] 
> Make sure you're running it on the `staging` environment

<img width="300" alt="Screenshot 2025-04-16 at 7 24 22 PM" src="https://github.com/user-attachments/assets/23f55c9a-933b-487c-8bbc-aabffbc249d1" />

### Creating the instance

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

## Secrets

> [!NOTE]
> Please update the environment variables whenever the variables are changed. Also note that the variables in that file are for the repository, and not for actions. Other environment variables should be documented separately below. 

We have a variety of secrets in our repository. Take a look at our [environments namespace](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/blob/main/environment.d.ts).

> [!IMPORTANT]
> Please update the CD-pipeline with any new secrets as those need to be deployed as well. 

### Action secrets

`DISCORD_WEBHOOK_URL`: We have a web hook for notifications, to change this, head to Settings -> Secrets and variables -> Actions. 

