The following Wiki contains instructions to create either an EC2 instance, or a Lightsail server. I highly recommend using a Static IP address as well for the instance for future use such as setting up Cloudflare. Commencing the server creation, you'll need to complete [the following steps to deploy the application](#Post-setup)

## Creating an EC2 instance

**I highly recommend setting up an EC2 instance despite this being a lengthier process.**

1. Head over to the [EC2 section on AWS](https://aws.amazon.com/pm/ec2)
2. Ensure that you are in the "**Asia Pacific (Sydney)**" server (this should be `ap-southeast-2`).

<img width="800" alt="Screenshot 2025-04-16 at 7 40 06 PM" src="https://github.com/user-attachments/assets/68091c2b-4d58-4fee-8d7f-2a00bada0f53" />

3. Click "**Launch instance**"
4. Enter a good name, such as `Encapsulate Production`
5. Select **Ubuntu** as the OS Image under "**Quick Start**", the `LTS` at the time of this documentation is `24.04`.  

<img width="800" alt="image" src="https://github.com/user-attachments/assets/1a7a482e-b510-43f4-853e-108123ad9193" />

6. For instance type, a minimum of `t2.small` is recommended(decent low cost and good specifications to host the application in `staging`), although for better performance and production traffic, `t2.medium` is recommended. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/d2a6677e-c367-41e9-893d-f9385fc05592" />

7. Select a key pair (either an existing one), or a new one. 

<img width="800" alt="Screenshot 2025-04-16 at 7 35 36 PM" src="https://github.com/user-attachments/assets/1a33c70a-82f4-4f6e-a13f-c2bc148a9d08" />

8. For network settings, theres a few steps to follow:

  * Select a VPC (if there are no existing VPCs), I strongly recommend using "**create a new default VPC.**" as this reduces the amount of time required to setup subnets, route tables, and internet gateways. 

<img width="800" alt="Screenshot 2025-04-16 at 8 02 45 PM" src="https://github.com/user-attachments/assets/fbe45f1b-be08-4bd6-935d-ca090fb2172f" />

<img width="500" alt="Screenshot 2025-04-16 at 8 02 31 PM" src="https://github.com/user-attachments/assets/2be05ac7-e9ec-4df7-ab0f-9c95ad5c49bf" />

  * I recommend copying the settings below for best efficiency (`xxxxxxxxxxxxxxxxx` is a placeholder):
  > [!NOTE]
  > If you just created the VPC, you will need to press the reload icon next to the fields: **VPC, Subnet, and Common security groups**

<img width="914" alt="Screenshot 2025-04-16 at 8 06 23 PM" src="https://github.com/user-attachments/assets/f9488f76-ac77-49a5-b17d-1b275a99dd7f" />

9. Configure the storage to something reasonable such as `20 GiB`. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/a8cbf132-c944-4b51-998d-f0cb2a80cea2" />

10. Launch Instance
11. Head over to the Security Groups and edit the recently created one, change the inbound rules to allow for All traffic from "**Anywhere-IPv4**", this lets us connect to the server from anywhere across the world. 

<img width="800" alt="Screenshot 2025-04-16 at 8 56 02 PM" src="https://github.com/user-attachments/assets/a06e575a-99bc-4c13-aa9f-06d000bd0dba" />

## Creating a Lightsail instance

I don't recommend AWS Lightsail although for ease of setup and the beginner friendliness, this is an easier way of deployment. 

1. Head over to [AWS Lightsail](https://lightsail.aws.amazon.com/)
2. Click "Create instance" to make a new host
3. Make sure the "Instance location" is set to **Sydney** (`ap-southeast-2`)
4. Pick **Linux/Unix** for the "Select a platform"
5. Choose Ubuntu at the latest LTS (Long Term Support) version, at the time of writing this documentation, this is `24.04 LTS`
6. Create or use an appropriate SSH key, e.g. `encapsulate_staging`, use a different format if this is for a different deployment. 

<img width="810" alt="Screenshot 2025-04-15 at 7 56 54 PM" src="https://github.com/user-attachments/assets/f4bfb3a6-4bac-46e7-9529-fbb123d9ba2a" />

7. To cut costs, under "Choose your instance plan", choose the plan with IPv4, a plan with at least 4GB of ram is recommended. 
8. Name the instance something relevant such as `encapsulate-staging`
9. **Create instance**
10. Follow post setup instructions

## Setting up an Elastic IP

Elastic IPs are useful during deployment, especially when using a provider such as Cloudflare, you want your IP to be static. 

1. Search and find the `Elastic IPs` option for EC2 feature

<img width="669" alt="image" src="https://github.com/user-attachments/assets/719db980-7ed3-446d-8e88-d608e9159e9d" />

2. Click "Allocate Elastic IP address"

<img width="800" alt="image" src="https://github.com/user-attachments/assets/71c9bf43-f877-4c16-8ada-09836cc11ee1" />

3. Click "Allocate", there is no need to change any settings, although ensure you're in the "**Asia Pacific (Sydney)**" region. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/a9ae78c8-eb73-4d94-961b-e23d6afb0db2" />

4. Once that has been created, click "Associate Elastic IP Address"

<img width="800" alt="image" src="https://github.com/user-attachments/assets/8b93d846-1b4c-4e88-886c-a43b3ea94532" />

5. Assign the Elastic IP Address to the correct `Instance`

<img width="800" alt="image" src="https://github.com/user-attachments/assets/525edca2-2c82-4f4d-88fa-fd671f2f8b20" />

6. Select the Private IP Address

<img width="800" alt="image" src="https://github.com/user-attachments/assets/210faf84-facc-4df9-a4b3-a37d86ed756a" />

7. Click "**Associate**", you should obtain a static IP like the following: `54.x.x.x`. You can use this for future reference!

<img width="800" alt="image" src="https://github.com/user-attachments/assets/cb624fa7-9562-4ec1-8de2-7945d1b2dae1" />

## Creating an S3 Bucket for CMS

## Post setup

1. Head over to the Github settings to find the "**Environments**" tab, select either `staging`, or `production`, depending on your needs.
2. Change or create the "**Environment Secrets**" listed below:
  * `EC2_SSH_KEY` - The contents of the `.pem` file that you downloaded from Amazon EC2 / Lightsail
  * `EC2_HOST` - The IP address (needs to be IPv4) of the instance used to host
  * `EC2_USERNAME` - The username, should be `root`
3. Over at the "**Actions**" tab of the repo, run the `Setup EC2 server` script, this enables root access, and installs dependencies such as `docker-compose`. Ensure that the correct environment has been selected. 
**NOTE:** You only run this **once** for initialisation. 

<img width="810" alt="image" src="https://github.com/user-attachments/assets/d245b255-f1a8-4248-b63d-4b99a7eb4949" />
