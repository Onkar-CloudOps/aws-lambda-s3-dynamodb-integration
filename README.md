# 🚀 AWS Lambda | S3 to DynamoDB Integration

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Lambda-orange?style=for-the-badge&logo=awslambda&logoColor=white" />
  <img src="https://img.shields.io/badge/Amazon-S3-red?style=for-the-badge&logo=amazons3&logoColor=white" />
  <img src="https://img.shields.io/badge/Amazon-DynamoDB-blue?style=for-the-badge&logo=amazondynamodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3.x-yellow?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/IAM-Security-green?style=for-the-badge&logo=amazonaws&logoColor=white" />
</p>

<p align="center">
  <b>⚡ Building an Event-Driven Serverless Architecture on AWS</b>
</p>

---

## 🌟 Project Overview

This project demonstrates a **serverless, event-driven architecture** on AWS.

Whenever a file is uploaded to or deleted from an Amazon S3 bucket, an AWS Lambda function is triggered. It processes the S3 event and stores the details in an Amazon DynamoDB table using Python and Boto3.

🎯 **Real-world use case:** Tracking changes to documents, images, and files without managing servers.

## 🏗️ Architecture Diagram

<img width="2400" height="1350" alt="s3_lambda_dynamodb_architecture" src="https://github.com/user-attachments/assets/5c53c803-9521-4f91-b7e0-d9327d06459c" />


## 🛠️ Technologies & AWS Services

| Technology         | Purpose                        |
| ------------------ | ------------------------------ |
| 🟠 AWS Lambda      | Serverless code execution      |
| 🪣 Amazon S3       | Object and file storage        |
| 🔵 Amazon DynamoDB | NoSQL database                 |
| 🔐 AWS IAM         | Identity and access management |
| 🐍 Python          | Lambda programming language    |
| 📦 Boto3           | AWS SDK for Python             |
| 📈 CloudWatch      | Logs and monitoring            |

## 🔄 How It Works

1. 👨‍💻 A user uploads or deletes a file in the S3 bucket.
2. 🪣 S3 generates an object created or removed event.
3. ⚡ The event triggers the Lambda function.
4. 🐍 Lambda reads the event details with Python.
5. 📊 Boto3 writes the details to the DynamoDB table.
6. ✅ The record can be verified in DynamoDB.

## 🚀 Practical Implementation

### 1️⃣ Create IAM Execution Role

- Open the IAM Console and go to **Roles → Create Role**.
- Select **AWS Service → Lambda**.
- Attach `AmazonDynamoDBFullAccess` (used in this demo).
- Also attach `AWSLambdaBasicExecutionRole` so the function can write CloudWatch Logs.
- Name the role `Lambda-DB-Role` and create it.

> 🔐 Security best practice: for production, replace Full Access with a custom policy allowing only `dynamodb:PutItem` on `newtable`.

### 2️⃣ Create an S3 Bucket

- Open the S3 Console and click **Create Bucket**.
- Provide a globally unique name, for example `14111989-bucket`.
- Select the AWS Region.
- Keep **Block Public Access** enabled and create the bucket.

### 3️⃣ Create a DynamoDB Table

- Open the DynamoDB Console and go to **Tables → Create Table**.
- Table name: `newtable`
- Partition key: `unique` (String)
- Create the table.

### 4️⃣ Create the Lambda Function

- Open the Lambda Console and click **Create Function**.
- Select **Author from scratch**.
- Function name: `DB-Update-Function`
- Runtime: Python
- Choose the existing role `Lambda-DB-Role`.

### 5️⃣ Configure the S3 Trigger

- Open the function and click **Add Trigger → S3**.
- Choose your bucket.
- Event types: **All object create events** and **All object removal events**.
- Add the trigger.

📌 **Important:** The S3 bucket and Lambda function must be in the same AWS Region.

### 6️⃣ Deploy the Python Code

```python
import boto3
from uuid import uuid4
from urllib.parse import unquote_plus

def lambda_handler(event, context):
    dynamodb = boto3.resource('dynamodb')
    table = dynamodb.Table('newtable')

    for record in event['Records']:
        table.put_item(
            Item={
                'unique': str(uuid4()),
                'Bucket': record['s3']['bucket']['name'],
                'Object': unquote_plus(record['s3']['object']['key']),
                'Size': record['s3']['object'].get('size', -1),
                'Event': record['eventName'],
                'EventTime': record['eventTime']
            }
        )

    return {
        'statusCode': 200,
        'body': 'S3 event details stored successfully!'
    }
```

Click **Deploy** to save the code.

### 7️⃣ Test the Project

- Upload an image, PDF, or any file to the bucket.
- Delete the file to test the removal event.

### 8️⃣ Verify DynamoDB Records

Open **DynamoDB → Tables → newtable → Explore table items**.

| Attribute   | Description                                  |
| ----------- | -------------------------------------------- |
| `unique`    | Unique record ID                             |
| `Bucket`    | S3 bucket name                               |
| `Object`    | File name (object key)                       |
| `Size`      | Size in bytes (`-1` if the event has none)   |
| `Event`     | S3 event name                                |
| `EventTime` | Event timestamp                              |

## 📸 Project Screenshots

### 1. IAM Execution Role

`Lambda-DB-Role` lets the Lambda service act on your behalf. It has the AWS managed `AmazonDynamoDBFullAccess` policy attached.

<img width="1357" height="668" alt="01-iam-role" src="https://github.com/user-attachments/assets/f1232b61-c072-4887-b5d9-bb1877e80977" />


### 2. Lambda Function with S3 Trigger

`DB-Update-Function` is connected to an S3 trigger. The Python code reads each event record and writes it to `newtable`.

<img width="1132" height="670" alt="04-dynamodb-create" src="https://github.com/user-attachments/assets/6371e6b9-9cab-4a10-8bfa-c7455e4077cc" />


### 3. File Uploaded to S3

`architecture.png` (209.8 KB) is stored in `14111989-bucket` in us-east-2 (Ohio).

<img width="1359" height="493" alt="03-s3-upload" src="https://github.com/user-attachments/assets/e62cac34-2252-4718-a001-374d7c27be4e" />


### 4. Upload Event Recorded

The upload created an `ObjectCreated:Put` record with a size of 214826 bytes. The item `1012` has only a key and no event data.

<img width="1365" height="677" alt="02-lambda-trigger" src="https://github.com/user-attachments/assets/6771a85e-319b-4b20-bc62-12651edd304c" />


### 5. File Deleted from S3

S3 confirms that the object was deleted successfully, with no failures.

<img width="1341" height="515" alt="05-s3-delete" src="https://github.com/user-attachments/assets/283947f6-b197-4247-8dbe-8b02375b047d" />


### 6. Delete Event Recorded

The deletion added an `ObjectRemoved:Delete` record. Its size is `-1` because the event carries no object size.

<img width="1364" height="621" alt="06-dynamodb-delete" src="https://github.com/user-attachments/assets/08166a67-f066-47cb-b69f-7d24a7e1f471" />


## 🧹 Resource Cleanup

1. Remove the Lambda trigger.
2. Delete the Lambda function.
3. Empty and delete the S3 bucket, including any object versions and delete markers.
4. Delete the DynamoDB table.
5. Delete the IAM role.

## 📚 Important Concepts

| Concept        | Explanation                          |
| -------------- | ------------------------------------ |
| Serverless     | No server provisioning or management |
| Trigger        | Event source that invokes Lambda     |
| Execution Role | IAM permissions assigned to Lambda   |
| Boto3          | Python SDK for AWS                   |
| Event-Driven   | Execution based on events            |
| CloudWatch     | Logs, metrics, and monitoring        |
| DynamoDB       | Fully managed NoSQL database         |

## 💡 Key Learnings

- Implemented an event-driven architecture.
- Integrated S3 with Lambda.
- Automated event storage in DynamoDB.
- Configured IAM execution permissions.
- Used Python and Boto3 for AWS automation.

## 👨‍💻 Author

**Onkar Borse**

🚀 AWS | DevOps | Cloud Engineering

💻 Skills: AWS | Linux | Git | GitHub | Jenkins | Docker | Terraform | Python

---

<p align="center"><b>⭐ If you find this project useful, don't forget to star the repository!</b></p>

<p align="center"><i>Learning by Doing | Building Real-World AWS Projects 🚀</i></p>
