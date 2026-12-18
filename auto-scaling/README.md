# AWS Auto Scaling – Practical

## About This Practical

Today, I learned and practised AWS Auto Scaling. I worked on creating a Launch Template, setting up an Auto Scaling Group, and connecting it with a Load Balancer.

I also tested how AWS automatically increases or decreases EC2 instances based on CPU usage.

## Work Completed

### 1. Launch Template
- Created a new Launch Template.
- Selected an Ubuntu AMI.
- Configured instance type, key pair and Security Group.
- Saved the Launch Template.

### 2. Load Balancer
- Created an Application Load Balancer.
- Created a Target Group.
- Configured HTTP traffic on port 80.
- Connected the Load Balancer with the Target Group.

### 3. Auto Scaling Group
- Created an Auto Scaling Group using the Launch Template.
- Selected the required VPC and subnets.
- Attached the Target Group.
- Configured instance capacity.

### Auto Scaling Configuration

| Setting | Value |
|---|---|
| Minimum Capacity | 1 |
| Desired Capacity | 2 |
| Maximum Capacity | 4 |

### 4. Scaling Policy
- Created a Target Tracking Scaling Policy.
- Selected Average CPU Utilization.
- Set the target value to 50%.
- Configured automatic scaling.

### 5. Testing
- Connected to the EC2 instance.
- Generated CPU load for testing.
- Monitored CPU usage in CloudWatch.
- Checked Auto Scaling Activity History.
- Verified new EC2 instances and Target Group health.

## AWS Services Used

- Amazon EC2
- EC2 Auto Scaling
- Launch Template
- Application Load Balancer
- Target Group
- Amazon CloudWatch

## What I Learned

- How to create and use Launch Templates.
- How Auto Scaling Groups work.
- Difference between scale-out and scale-in.
- How Load Balancer distributes traffic.
- How CloudWatch monitors CPU utilization.
- How AWS automatically manages EC2 instances.

## Conclusion

This practical helped me understand how Auto Scaling works with EC2 and Load Balancer. I also got hands-on experience with automatic scaling based on CPU utilization.

## Screenshots

I have added screenshots of my practical work in the Screenshots folder.
