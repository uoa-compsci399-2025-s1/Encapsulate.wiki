This page details the process of creating an S3 bucket on AWS.

# S3 creation

1. [AWS S3](https://aws.amazon.com/s3/)

2. Ensure that you are in the "Asia Pacific (Sydney)" server (this should be `ap-southeast-2`).

3. Click **Create bucket**

4. Enter a globally unique name under **Bucket name**
<img width="1412" alt="Screenshot 2025-05-26 at 2 43 03 PM" src="https://github.com/user-attachments/assets/9d0565a7-90e9-4696-a1a1-56d7c9b0e32d" />

Choose the default options for the following sections ⬇️

<img width="1415" alt="Screenshot 2025-05-26 at 2 40 37 PM" src="https://github.com/user-attachments/assets/c7e9beb5-57a4-4e11-b5a4-16a7d238e528" />

<img width="1410" alt="Screenshot 2025-05-26 at 2 41 05 PM" src="https://github.com/user-attachments/assets/4911585f-b2e1-41fc-be73-26a38ae8f481" />

<img width="1416" alt="Screenshot 2025-05-26 at 2 42 19 PM" src="https://github.com/user-attachments/assets/a2975275-e985-4c8d-82d8-c5d97306a731" />

5. Add the bucket name and AWS region to GitHub environment variables
<img width="792" alt="Screenshot 2025-05-26 at 2 56 00 PM" src="https://github.com/user-attachments/assets/be929e7c-0fa8-4e4b-8cf4-577221cfc7eb" />


***

# IAM user creation

1. [AWS IAM](https://aws.amazon.com/iam/)

2. Click **Users**
<img width="772" alt="Screenshot 2025-05-26 at 2 44 50 PM" src="https://github.com/user-attachments/assets/a470b431-34a3-4415-a09d-a31d0eb23f98" />

3. Click **Create User**
<img width="1136" alt="Screenshot 2025-05-26 at 2 45 23 PM" src="https://github.com/user-attachments/assets/76a79416-c92c-46b5-9430-a18e44dca943" />

4. Enter a name

5. Set the following permissions:
Permissions options: `Attach policies directly`
Permission policies: `AmazonS3FullAccess`
<img width="1145" alt="Screenshot 2025-05-26 at 2 46 06 PM" src="https://github.com/user-attachments/assets/274c1b8a-bb78-4b51-8531-83a60387ad82" />

6. Click **Create User**
<img width="1134" alt="Screenshot 2025-05-26 at 2 46 53 PM" src="https://github.com/user-attachments/assets/819a3a72-4f81-4f1e-8923-56a5c5ed27df" />

7. Click **Create access key**
<img width="1140" alt="Screenshot 2025-05-26 at 2 47 44 PM" src="https://github.com/user-attachments/assets/534114eb-3e12-40ac-afd9-7f8d06c2a27a" />

8. Choose `Application running outside AWS` under Use Case
<img width="600" alt="Screenshot 2025-05-26 at 2 48 09 PM" src="https://github.com/user-attachments/assets/360a2a89-f726-46e2-8967-66bab3e0ba02" />

9. Click **Create access key**

10. Add the `Access key` and `Secret access key` to the GitHub environment secrets
<img width="904" alt="Screenshot 2025-05-26 at 2 49 31 PM" src="https://github.com/user-attachments/assets/260c3b17-547a-4d83-a364-e7b0b27eadfa" />
GH environment secrets ⬇️
<img width="791" alt="Screenshot 2025-05-26 at 2 53 50 PM" src="https://github.com/user-attachments/assets/eb14c7fa-4a5f-459d-a975-33b5dc070a76" />

