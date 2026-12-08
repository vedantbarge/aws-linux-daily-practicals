# Amazon EBS – Daily Practical

This repository contains my daily hands-on practice with Amazon Elastic Block Store (EBS). I am learning how to create storage volumes and attach them to EC2 instances running different operating systems.

## Day 1 – Create and Attach EBS Volume to Windows EC2

### Objective
To create a new EBS volume and attach it to a Windows EC2 instance.

### Practical Steps
1. Opened the EC2 service in AWS Console.
2. Created a new EBS volume.
3. Selected the volume type and size.
4. Checked the Availability Zone of the Windows EC2 instance.
5. Attached the EBS volume to the Windows EC2 instance.

### What I Learned
- Basic concepts of Amazon EBS.
- How to create an EBS volume.
- How to attach an additional volume to a Windows EC2 instance.
- Why the EBS volume and EC2 instance must be in the same Availability Zone.

### Screenshots
Screenshots are available in the `screenshots/Day-01/` folder.

**Status:** Completed

---

## Day 2 – Attach and Mount EBS Volume to Linux EC2

### Objective
To create an EBS volume, attach it to a Linux EC2 instance and make it available for storing data.

### Practical Steps
1. Created a new EBS volume in AWS Console.
2. Checked the Availability Zone of the Linux EC2 instance.
3. Attached the EBS volume to the Linux EC2 instance.
4. Used the `lsblk` command to identify the newly attached disk.
5. Formatted the disk using the `mkfs` command.
6. Created a directory named `/dir1` for mounting the volume.
7. Mounted the EBS volume to the directory.

### Commands Used

**1. Check available disks**
lsblk

**2. Format the new disk with XFS**

sudo mkfs -t ext3 /dev/nvme1n1


**3. Create a directory**

sudo mkdir /dir1

**4. Mount the EBS volume**

sudo mount /dev/nvme1n1 /dir1


**5. Verify the mount**
df -h

**6. Check mounted disk**
lsblk

### What I Learned
- How to attach an EBS volume to a Linux EC2 instance.
- How to identify additional disks using `lsblk`.
- How to format a disk using the `mkfs` command.
- How to create a directory and mount an EBS volume.
- How to verify mounted storage using `df -h`.

### Screenshots
Screenshots are available in the `screenshots` folder.

**Status:** Completed

---

# Day 3 – AWS EBS Snapshot Practical

Today I learned about EBS snapshots and how to use them for backup and recovery. I also practiced copying snapshots between AWS regions and sharing them with another AWS account.

## Practical Tasks

1. Created a snapshot from an existing EBS volume.
2. Checked the snapshot status after creation.
3. Copied the snapshot from one AWS region to another region.
4. Shared the snapshot with another AWS account by updating snapshot permissions.
5. Checked the shared snapshot from the receiving account.

## What I Learned

- How to create and manage EBS snapshots.
- How to copy snapshots across different AWS regions.
- How to share snapshots between different AWS accounts.
- How snapshots can help with backup and disaster recovery.

## Use Cases

- Taking backups of important data.
- Recovering data when a volume is deleted or damaged.
- Maintaining backups in another AWS region.
- Sharing backups between AWS accounts.

## Screenshots

- EBS snapshot creation
- Snapshot completed status
- Cross-region snapshot copy
- Snapshot visible in the second AWS account

## Conclusion

Today I got practical knowledge of EBS snapshot management, cross-region copying, and cross-account sharing. These features are useful for data protection and disaster recovery in AWS.
