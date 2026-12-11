
# AWS S3 – Day 1

## Work Completed

Today I performed the following practicals using Amazon S3:

- Created an S3 bucket.
- Uploaded files to the bucket.
- Accessed files using object URLs.
- Generated and tested pre-signed URLs.
- Enabled S3 bucket versioning.
- Checked different versions of uploaded files.
- Practiced recovering a deleted file using a delete marker.

## Outcome

Successfully completed basic S3 bucket operations, file access, pre-signed URLs, versioning, and file recovery.



# AWS S3 – Day 2

# AWS S3 Practicals

## 1. Static Website Hosting
- Created an S3 bucket.
- Uploaded website files (HTML, CSS and JavaScript).
- Enabled static website hosting.
- Configured bucket permissions and public access.
- Tested the website using the S3 website endpoint.

## 2. S3 Bucket Replication
- Created source and destination buckets.
- Enabled versioning on both buckets.
- Configured an IAM role for replication.
- Created a replication rule.
- Uploaded files to the source bucket.
- Verified replicated files in the destination bucket.

## Services Used
- Amazon S3
- AWS IAM

## Learning Outcome
Practised hosting a static website using Amazon S3 and replicating files between S3 buckets.
# AWS S3 Practical Using Linux CLI

## About
Today I practiced working with AWS S3 from a Linux EC2 instance using AWS CLI. I learned how to manage buckets and files directly from the terminal without using the AWS Management Console.

## What I Did
- Created S3 buckets using Linux commands.
- Uploaded files from Linux to an S3 bucket.
- Uploaded complete folders to S3.
- Copied files from one S3 bucket to another.
- Moved files between two S3 buckets.
- Deleted individual files from a bucket.

## Commands Practiced

- `aws s3 ls` – Check buckets and files.
- `aws s3 mb` – Create a bucket.
- `aws s3 cp` – Copy files.
- `aws s3 mv` – Move files.
- `aws s3 rm` – Delete files.

## What I Learned
I got practical experience managing S3 through the Linux terminal. I also understood the difference between copying, moving, syncing and deleting files using AWS CLI.

## Tools Used
- AWS S3
- Linux EC2
- AWS CLI
