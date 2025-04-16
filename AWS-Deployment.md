## Creating an EC2 instance

**I highly recommend setting up an EC2 instance despite this being a lengthier process. **

1. Head over to the [EC2 section on AWS](https://aws.amazon.com/pm/ec2)
2. Ensure that you are in the "**Asia Pacific (Sydney)**" server (this should be `ap-southeast-2`).

<img width="800" alt="Screenshot 2025-04-16 at 7 40 06 PM" src="https://github.com/user-attachments/assets/68091c2b-4d58-4fee-8d7f-2a00bada0f53" />

3. Click "**Launch instance**"
4. Enter a good name, such as `Encapsulate Production`
5. Select **Ubuntu** as the OS Image under "**Quick Start**"

<img width="150" alt="Screenshot 2025-04-16 at 7 41 20 PM" src="https://github.com/user-attachments/assets/62c9a05b-9169-46d6-aac6-43a32d2d1ee5" />

6. For instance type, we recommend `t3a.medium` which has a decent low cost and good specifications to host the application

<img width="800" alt="Screenshot 2025-04-16 at 7 42 00 PM" src="https://github.com/user-attachments/assets/2f988326-8aa1-4dc4-994d-7248f826f072" />

7. Select a key pair (either an existing one), or a new one. 

<img width="800" alt="Screenshot 2025-04-16 at 7 35 36 PM" src="https://github.com/user-attachments/assets/1a33c70a-82f4-4f6e-a13f-c2bc148a9d08" />

8. For network settings, theres a few steps to follow:
  * Select a security group, use `launch-wizard` for this or one of your own VPCs. 

<img width="500" alt="Screenshot 2025-04-16 at 7 47 10 PM" src="https://github.com/user-attachments/assets/d19cbcb0-3eb3-4dc0-ae65-ed85c15d266d" />

  * Click "**Edit**" and set "**Auto-assign public IP**" to enable

<img width="576" alt="Screenshot 2025-04-16 at 7 47 40 PM" src="https://github.com/user-attachments/assets/63fc6e6a-a180-4025-8f8e-b5bd64a8d775" />

## Creating a Lightsail instance

**NEEDS UPDATING**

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

