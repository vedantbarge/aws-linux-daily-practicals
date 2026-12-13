

# AWS Application Load Balancer Practical

## About This Practical

In this practical, I worked on AWS Application Load Balancer (ALB) to understand how incoming web traffic is distributed between multiple EC2 instances.

I launched two EC2 Linux instances, deployed a different webpage on each server and connected both instances to an Application Load Balancer.

I tested the setup using the ALB DNS name and checked the responses from both servers.

## AWS Services Used

- Amazon EC2
- Application Load Balancer
- Target Groups
- Security Groups
- Apache Web Server

## Configuration

- Region: US East (Ohio)
- Operating System: Amazon Linux
- EC2 Instances: 2
- Load Balancer: Application Load Balancer
- Listener: HTTP (Port 80)
- Target Group: ALB-TG
- Web Server: Amazon Linux

## Practical Steps

1. Created two EC2 Linux instances.
2. Installed Apache on both instances.
3. Deployed a travel website on the first server.
4. Deployed a simple test webpage on the second server.
5. Created a target group and registered both EC2 instances.
6. Configured security groups to allow HTTP traffic.
7. Created an internet-facing Application Load Balancer.
8. Configured an HTTP listener on port 80.
9. Connected the listener to the target group.
10. Tested the Load Balancer using its DNS name.

## Testing

After completing the configuration, I opened the Load Balancer DNS name in my browser and refreshed the page multiple times.

I was able to see responses from both EC2 instances.

This helped me understand how an Application Load Balancer distributes incoming traffic between registered targets.

## Screenshots

All practical screenshots are available in the Screenshots folder.

- EC2 Instances
- Target Group Configuration
- Target Health Status
- Application Load Balancer
- Listener Configuration
- Travel Website on Server 1
- Test Webpage on Server 2
- Load Balancer Testing

## What I Learned

- How to create an Application Load Balancer.
- How to create and configure target groups.
- How to register EC2 instances.
- How to configure listeners and security groups.
- How health checks work.
- How to test traffic distribution between two EC2 instances.

## Conclusion

Successfully completed this practical and gained hands-on experience with AWS Application Load Balancer by connecting two EC2 instances and testing traffic distribution through the ALB DNS name.
