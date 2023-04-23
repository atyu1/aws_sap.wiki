# RPO & RTO

## Recovery Point Objective (RPO)
- How often we run backup
- Data between backup and disaster is lost
- Higher RPO means more frequent backups = Higher Cost / Less data loss
- Example of RPO is backup every 1h, 10m, 1m

## Recovery Time Objective (RTO)
- How fast we can recover from disaster
- How much time we are willing to give for recovery time
- Faster Recovery = Higher Cost

# Strategies
- Following strategies goes from Lowest RTO to Highest

## 1. Backup & Restore
- High RPO and RTO
- For example saving backup data or snapshot of services to S3
- High RTO is due to time, while we recover data and services
- Cheapest

## 2. Pilot Light
- Medium RPO and RTO
- Small part of Application is running on AWS
- Example DB is in AWS and running data replication into it
- Other services are not ready
- If On prem fail, we can recreate the rest of the Application/Services
- Route 53 can help to send traffic quickly to newly deployed Application
- Cost savings
- Takes time to create services

## 3. Warm Standby
- Full Application is running but in smallest possible scale
- Route 53 can send data to on prem
- On failure it will route traffic to AWS
- We can leverage after automatic scalling
- ELB and EC2 and so must run so its more costly

## 4. Multi Site - Hot Site
- Lowest RTO
- HA deployment of Apllication for both on prem and cloud (full production on both)
- We route traffic and leverage both environemnts
- Expensive
- This can be also a case with Multi Site on Cloud only (DB migration via DBMS constantly)

# AWS Backup
- Fully AWS Managed
- Manage all backup for various services from central place (good to have overview)
- Supports plenty of services EC2, DRS, EBS, S3, EFS, DocumentDB, ...
- Cross Region backups is possible to configure
- Point in Time Recovery supported
- On-Demand and Scheduled Backups
- Backup Plans define frequency and retention period and other features

# AWS Fault Injection Service (FIS)
- Used to leverage Chaos Monkey
- Test failures, high CPUs and other issues
- Supporting specific Services, ECS, EKS, EC2, ...
- Use templates which defines disruptions
- After generates reports to see the results

# Notes
- Automated backups and snapshots are good use cases
- Use snowball and snowcone for on pre migration 
- Leverage and know which services are HA by default (ELB, Route53, S3, ...)
- DB Multi AZ - use them to increase HA
- Direct Connect can have Site-to-Site VPN as a backup link
- Replicate data if possible (Aurora, S3, ...)
- Leverage Automation (Cloudformation, CloudWatch Alarms, AWS Lambda for events)
- Always test and simulate disasters to know how system behaves 