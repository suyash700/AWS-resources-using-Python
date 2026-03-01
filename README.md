# AWS-resources-using-Python
# 🚀 AWS SDK Assignment – Launching AWS Resources using Python (boto3)

## 📌 Objective
Create and manage AWS resources using Python SDK (boto3):

- EC2
- IAM
- VPC
- S3

---

# 🛠 Prerequisites

- AWS Account
- Python 3.x installed
- AWS CLI installed
- boto3 library

---

# 🔹 Step 1: Install boto3

```bash
pip install boto3
```

---

# 🔹 Step 2: Configure AWS CLI

```bash
aws configure
```

Enter:
- AWS Access Key
- AWS Secret Key
- Region (example: ap-south-1)
- Output format: json

Verify configuration:

```bash
aws configure list
```

---

# 🔹 Step 3: Create S3 Bucket (s3.py)

```python
import boto3

s3 = boto3.client('s3', region_name='ap-south-1')

bucket_name = "your-unique-bucket-name-12345"

s3.create_bucket(
    Bucket=bucket_name,
    CreateBucketConfiguration={'LocationConstraint': 'ap-south-1'}
)

print("S3 Bucket Created Successfully")
```

<img width="1507" height="938" alt="Screenshot 2026-03-01 194404" src="https://github.com/user-attachments/assets/16bb5381-f7d1-4f43-a339-8cdede1c7f36" />


Run:

```bash
python s3.py
```

## Verify

<img width="1913" height="914" alt="Screenshot 2026-03-01 194325" src="https://github.com/user-attachments/assets/cbd71b70-e446-4df6-8143-32ee004b481f" />


---

# 🔹 Step 4: Create IAM User (iam.py)

```python
import boto3

iam = boto3.client('iam')

iam.create_user(UserName='sdk-user')

print("IAM User Created Successfully")
```

<img width="1596" height="942" alt="Screenshot 2026-03-01 194432" src="https://github.com/user-attachments/assets/fe1d14d8-8d17-4bb6-a8c5-d8dfdb7d7511" />

Run:

```bash
python iam.py
```

## Verify

<img width="1919" height="925" alt="Screenshot 2026-03-01 194505" src="https://github.com/user-attachments/assets/86b56323-6483-430f-9c07-f18c06ad4b2c" />

---

# 🔹 Step 5: Create VPC (vpc.py)

```python
import boto3

ec2 = boto3.client('ec2', region_name='ap-south-1')

response = ec2.create_vpc(CidrBlock='10.0.0.0/16')

print("VPC Created:", response['Vpc']['VpcId'])
```

<img width="1618" height="943" alt="Screenshot 2026-03-01 194606" src="https://github.com/user-attachments/assets/3680d292-451b-4fe5-a9a0-25c7cc285f64" />


Run:

```bash
python vpc.py
```

## Verify

<img width="1919" height="907" alt="Screenshot 2026-03-01 194657" src="https://github.com/user-attachments/assets/d73c1ea9-6df4-4cd8-8397-b8144e1d4f3a" />


---

# 🔹 Step 6: Launch EC2 Instance (ec2.py)

⚠ Important:
- Use correct AMI ID from your region
- Use correct Key Pair name (without .pem)

```python
import boto3

ec2 = boto3.resource('ec2', region_name='ap-south-1')

instance = ec2.create_instances(
    ImageId='your-correct-ami-id',
    MinCount=1,
    MaxCount=1,
    InstanceType='t3.micro',
    KeyName='your-keypair-name'
)

print("Instance Created:", instance[0].id)
```

<img width="1840" height="920" alt="Screenshot 2026-03-01 200001" src="https://github.com/user-attachments/assets/f733d9d7-3313-4126-95e6-acc97ef05c25" />


Run:

```bash
python ec2.py
```

## Verify

<img width="1911" height="908" alt="Screenshot 2026-03-01 200016" src="https://github.com/user-attachments/assets/26f7569b-43ed-4484-bbde-3d8bfc7427f3" />

---



# 📸 Screenshots Required

- AWS CLI configured
- S3 bucket created
- IAM user created
- VPC created
- EC2 instance running
- Terminal outputs

---

# 🧹 Cleanup (Important)

Terminate EC2 instance after demo:

EC2 → Select Instance → Terminate

Delete:
- S3 bucket
- IAM user
- VPC

---

# ✅ Output

All AWS resources were successfully created using Python boto3 SDK.

## Author: Suyash Dahitule
