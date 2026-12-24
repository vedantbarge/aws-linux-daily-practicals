# S3 to DynamoDB Automation using AWS Lambda

## About the Practical

Today, I worked on an AWS practical using S3, Lambda, and DynamoDB.

The main purpose of this practical was to automate database records whenever a file is uploaded or deleted from an S3 bucket.

I used AWS Lambda with Python to connect S3 and DynamoDB.

## AWS Services Used

- Amazon S3 – To store files.
- AWS Lambda – To run Python code automatically.
- Amazon DynamoDB – To store file details.
- IAM – To manage permissions.
- CloudWatch – To check Lambda execution logs.

## How It Works

1. First, I created an S3 bucket and a DynamoDB table.
2. I created a Lambda function using Python.
3. I configured S3 event notifications to trigger Lambda.
4. When I uploaded a file to S3, Lambda automatically added its details to DynamoDB.
5. When I deleted a file from S3, Lambda automatically removed its record from DynamoDB.

## DynamoDB Table

Table Name: `S3FileRecords`

The table stores:
- File Name
- Bucket Name
- Upload Status

## Testing

I tested the automation by uploading and deleting files from my S3 bucket.

- After uploading a file, its record was added to DynamoDB.
- After deleting a file, its record was removed from DynamoDB.

Both operations worked successfully.

## What I Learned

- How S3 event notifications work.
- How to trigger Lambda automatically.
- How to connect Lambda with DynamoDB.
- How to use Python and Boto3 for AWS automation.
- How to manage IAM permissions.
- How to check execution logs in CloudWatch.

## Conclusion

This practical helped me understand how different AWS services work together to automate tasks. I also got hands-on experience with event-driven automation using Lambda and Python.

**Services:** AWS S3 | Lambda | DynamoDB | IAM | CloudWatch | Python | Boto3
