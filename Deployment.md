## Deploying and AWS Setup

We recommend hosting Encapsulate on [AWS EC2](https://aws.amazon.com/pm/ec2) or [AWS Lightsail](https://lightsail.aws.amazon.com/) for a low and budget friendly cost. 

There are instructions for creating an [EC2 instance](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/wiki/AWS-Deployment#creating-an-ec2-instance), alternatively here are also instructions for creating a [lightsail server](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/wiki/AWS-Deployment#creating-a-lightsail-instance). 

## Using turbo repo

We are using [Turborepo](https://turborepo.com) to cache all of our builds, CI runs, and dependencies. This makes it extremely quick to run CI/CD pipelines as repeated checks will be skipped, saving duplicate run time, and deployment build times (the build is downloaded directly from Vercel, without having to run the slow Next builds). 

For more information on how this work in our repository, [this link is helpful](https://turborepo.com/docs/guides/single-package-workspaces), for setup, please visit [this link](https://turborepo.com/docs/guides/ci-vendors/github-actions#remote-caching)

To setup Turborepo, the `TURBO_SECRET` is stored within the general repository secrets, while `TURBO_TEAM` is stored within the general repository variables. 

<img width="800" alt="Screenshot 2025-06-10 at 12 12 56 AM" src="https://github.com/user-attachments/assets/2dd3f448-1e1a-4e39-a70d-20574f58e090" />

<img width="800" alt="Screenshot 2025-06-10 at 12 13 40 AM" src="https://github.com/user-attachments/assets/1ad436b9-e62c-4943-bea1-919ccbb3c94e" />

## Staging

Our staging is automatically deployed with Actions whenever a pull request is merged to `main`, via our [CD pipeline](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/actions/workflows/cd-pipeline.yml). 

Alternatively, you may manually deploy it in the [Actions tab](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/actions) and run the workflow:

> [!NOTE] 
> Make sure you're running it on the `staging` environment

<img width="300" alt="Screenshot 2025-04-16 at 7 24 22 PM" src="https://github.com/user-attachments/assets/23f55c9a-933b-487c-8bbc-aabffbc249d1" />

## Production

Production must be manually deployed via the [CD Pipeline](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/actions/workflows/cd-pipeline.yml). Ensure that the environment is set to `production`, opposed to the `staging` environment. 

## Secrets

> [!NOTE]
> Please update the environment variables whenever the variables are changed. Also note that the variables in that file are for the repository, and not for actions. Other environment variables should be documented separately below. 
>
> You can do this by going to the "**Environments**" tab in the Github settings and filling out the "**Environment secrets**" with the respectful key and values. 
> 
> Please also update the CD-pipeline with any new secrets as those need to be deployed as well. 

We have a variety of secrets in our repository. Take a look at our [environments namespace](https://github.com/uoa-compsci399-2025-s1/capstone-project-2025-s1-team-8/blob/main/environment.d.ts).

### Action secrets

`DISCORD_WEBHOOK_URL`: We have a web hook for notifications, to change this, head to Settings -> Secrets and variables -> Actions. 

### Deployment debugging

```sh
# Install Node Version Manager (NVM)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm

# Use NVM to install node and Corepack to install PNPM
nvm install
nvm use
corepack enable pnpm

# Install deps
pnpm i

# Used to remove all docker cache and reinstall
docker-compose down --rmi all --volumes --remove-orphans

# Restart
docker-compose up -d --build
```