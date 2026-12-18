# AWS EC2 – Practical Implementation

## Overview
Today, I practised different Amazon EC2 features using Linux, Ubuntu, and Windows instances. I also worked on website deployment, Elastic IP configuration, AMI creation, cross-region AMI copying, and sharing AMIs with another AWS account.

## Practical 1: Launch 3 EC2 Instances and Deploy Websites

Created three EC2 instances using different operating systems:

- Linux (Amazon Linux)
- Ubuntu
- Windows Server

### Work Performed
- Launched three EC2 instances.
- Connected to Linux and Ubuntu using SSH.
- Connected to Windows using RDP.
- Installed and configured web servers.
- Deployed a website on each instance.
- Accessed the websites using their public IP addresses.

## Practical 2: Allocate and Associate Elastic IP

### Work Performed
- Allocated two Elastic IP addresses.
- Associated the Elastic IP addresses with Linux EC2 instances.
- Verified connectivity using the Elastic IP addresses.
- Tested website access using the assigned Elastic IP.

**Learning:** Elastic IP provides a static public IPv4 address that can be associated with an EC2 instance.

## Practical 3: Create an AMI and Launch a New Instance

### Work Performed
- Selected an existing EC2 instance.
- Created an Amazon Machine Image (AMI).
- Waited for the AMI creation process to complete.
- Used the created AMI to launch a new EC2 instance.
- Verified the new instance and its configuration.

**Learning:** An AMI is a template that can be used to launch EC2 instances with a similar configuration.

## Practical 4: Copy AMI to Another AWS Region

### Work Performed
- Selected the created AMI.
- Used the Copy AMI option.
- Selected another AWS region as the destination.
- Started the AMI copy process.
- Verified the copied AMI in the destination region.

**Learning:** AMIs can be copied between AWS regions to support disaster recovery and regional deployment.

## Practical 5: Share AMI with Another AWS Account

### Work Performed
- Selected the created AMI.
- Updated AMI launch permissions.
- Added another AWS account ID to the AMI sharing permissions.
- Verified the sharing configuration.

**Learning:** AMIs can be shared with other AWS accounts, allowing them to launch EC2 instances using the shared image.

## AWS Services and Concepts Practised

- Amazon EC2
- Linux and Ubuntu
- Windows Server
- Elastic IP
- AMI Creation
- AMI Copy Across Regions
- Cross-Account AMI Sharing
- Website Hosting

## Conclusion

Through these practicals, I gained hands-on experience with EC2 instance management, website deployment across different operating systems, static IP configuration, and AMI management across AWS regions and accounts.

This practical helped me understand how EC2 can be used for server deployment, backup, migration, and recovery.
