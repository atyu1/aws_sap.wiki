### Custom notes for AWS SAP preparation 

- IAM Permission Bundaries can be applied to users and roles only - not to groups
- IAM Policies follow EPARC - Effect, Principal, Action, Resource, Condition
- IAM Access Analyzer - defined zone of trust is ok, check every access beyond and report, like S3 access via role but account have too, etc
- IAM Access Analyzer Policy Validation - validates Access Policies against best practices- provides warnings
- IAM Access Analyzer Policy Generator - Helps to create policies based on activity - least privilege
- STS used just for cross account, third party or services access
- Evaluation Logic:
  - `DORIIAMS`
  - `D`eny - explicit deny in any policy
  - `O`rganizational SCP - if no explicit allow, deny
  - `R`esource based policy if no explicit deny, allow
  - `I`dentity based polic - if no explicit allow, deny
  - `IAM` Policy - if no explicit allow, deny
  - `S`ession policy - if no explicit allow, deny

- RAM most common usesaces:
  - Share VPC Subnet - does not share Security Groups
  - Share Prefix list - can be applied for SG in other account
  - Share Outbound Route 53 Resolver

- Cloudtrail - keeps logs for 90 daya - for longer move to Cloudwatch/S3 with Athena
- Cloudtrail Insight - watch unusual activities, login attempts, missing regular logins, limit hit, ... (based on baseline and analyze by ML)
- Cloudtrail can send any events logged (like AsumeRole API was made) and send to EventBridge -> SNS
- Cloudtrail - EventBridge is the fastest reaction, CloudWatch can count and do alerts after for example 5 unsuccessful logins,...

- KMS - User Managed (Customer management and rotation), AWS Managed (viewable), AWS Internal (used but not visible)
- KMS Created - regular - External Keys - imported to KMS
- Import to KMS - only symetric keys and not with CloudHSM, no rotation
- KMS Multi Region keys - primary in one main region, replicates keys to multiple region, same ID,name and so
- CloudHSM - Keystore for KMS - can be used for HTTPS SSL offloading - behind EC2, keys never leave HSM

- SSM Parameter Store - using KMS and IAM Policies, tree structure for Department, App and policies
- SSM Parameter Store Policies - allow to Expire - TTL, with support of change notification to EventBridge
- Secrets Manager - more costly but it support automatic rotation (possible to do via lambda)

- RDS Security
  - Supports TDE for Oracle
  - IAM Authentication for Postgres, MariaDB, Mysql
  - Authorization can be only within RDS
  - Cloudtrail is not tracking
  - Encrypt EBS below is only via snapshots

- S3 Access Points - makes easier to apply policies to folders in buckets, we can group folders and apply policy
  - All Access Points have on DNS name
  - It supports access only from VPC Endpoint
  - Multi Region Access Points - supports multiple buckets from multiple regions - provides access to nearest bucket low latency or failover control as Active/Standby
- S3 Object Access Lambda Points - special Access points which use Lambda (Redact Content or Enrich), this lambda connects to regular Access Point (can be reused)

- Amazon Inspector - uses SSM to analyze EC2 OS level access or vulnereabilities (CVEs) - checks if there are new cves
  - It is used for ECR Images to scan regularly
  - Validating lambda security too
  - Reports to Security hub and Event Bridge

- GuardDuty - secure account by checking cloudtrail, VPC flow logs and dns logs and more optional
  - help against cryptocurrency attacks
  - one account can be admin - delegated administrator
  - findings are sent to EventBrdige 

- Amazon Detective - automatically find a root cause of security incident by analysing more logs

- `Storage`
- Amazon DataLifecycle manager vs Backup
  - DLM is for managing EBS Snapshots and tagging them, create AMI
  - Backup is bigger and do backup for more services
- EBS not encrypted by default but can be enabled to after every new EBS is encrypted

- EFS - Security groups manage access
  - EFS Access Points can limit access to specific folders via IAM permissions
  - If provisioned, accessible via DX or VPN

- S3
  - Storage Lens - Analyze cost, best practices, anomalies, ... for organization and create dashboard
  - free - have access to 28 metrics and for 14 days
  - premium - more metrics, sends notifications to cloudwatch, ...

- Cloudwatch
  - Supports failover by having one primary and backup origin
  - OAC - Limit access only to Cloudfront
  - Lamda@edge - used for authorization/authentication, bot prevention, header/request/response manipulation, A/B testing
  - Lambda@edge deployed at ragional cache, longer execution time 5-30s, node.sj/python
  - Cloudfront functions deployed at the edge, pure javascript, shorter execution <1ms
  - Viewer modifications can be done only either on cloudfront fuctions or lambda@edge
  - Lambda@edge can be used to reduce latency if not cached by sending request to the origin in region closer to customer

- AWS FSx - Does not support automatic migration to multiAZ if singleAZ is created, two options:
  1. Create new FSx as MultiAZ and use datasync
  2. Make a backup, shutdown and recreate a multiAZ from backup

- Amazon Lambda
  - Max 10G memory
  - CPU linked to RAM - max 6vcpu = 10G
  - Timeout 15 min
  - /tmp = 10G space
  - deployment package - code = 50MB (zipped) or 250 MB unzipped
  - Concurency - max 1000 lambda executions (when scalling, max number of processes)
  - We can limit per function to avoid that one service (like APIGateway will use all 1000 and step  function will not have any left)
  - CodeDeploy can help to shift lambda's to new version - Linear (e.g. change every 10min 10% traffic), Canary (test on 10% traffic for 5m and after shift all) or all at once

- AWS Step Functions
  - Can invoke Lambda, ECS, Batch jobs, run other step functions, load data from DynamoDB, send message to sns or sqs
  - JSON representation of flow
  - Step functions can be invovked by CLI, Console, API, Lambda, API GW, Step Functions
  - Mechanical turk is `not` working with Step functions - use older SWF
  - 2 kind of workflows:
    - Standard - execution max 1 year, more expensive
    - Express - max 5min, cheaper, supports synchronous or asynchronous modes

- Kinesis 
  - Streams - real time ingest data and forward (to custom consumers or Firehose), replay capability, can hold data up to 365 days
  - Firehose - can send data to 3rd party, AWS S3, Opensearch or Redshift, custom endpoint HTTP can be supported to, can send to S3 after failed push
  - Firehose sends data in batches (not fully real time) either after min 60s or 1MB (first fill win), can be modified the limit
  - Analytics - Can anlyse input streams by SQL language and generate output streams or Error streams for results, input can be Kinesis Firehose or Streams

- API Gateway
  - Timeout 29 sec- generates HTTP Error 504
  - 10 Mb max payload size
  - Can invoke other services like step functions
  - If lambda working bad returns 502
  - Supported Authentications - IAM, Lambda (custom authenticator), Cognito
  - Usage Plans - defines who and how fast can access API methods
  - Supports websockets
  - API GW Resource Policy - supports filtering on API GW side, like source VPC or VPCe

- Redshift
  - Based on Postgres - OLAP = online analytical processing
  - Scale to Petabyte data
  - Columnar
  - Good if we ha frequent processing due to provisioned infra - not good for sporadic (Athena is better for that)
  - Loading data to it via S3 copy, kinesis firehose, dynamodb, dms, ...
  - Supports for some clusters Multi-AZ
  - 2 types of nodes:
    1. Leader planning - query results, aggregate it
    2. Compute node - do the processing
  - Supports snapshots: Automated (takes and deletes frequently) or Manual - both can be used for cross region copy
  - Snapshot can be restore to new cluster
  - `Redshift Spectrum` = supports to read data from S3 directly/live but Redshift cluster must be running for that
  - `Redshift Workload Manager - RWM` - queues with priorities to avoid long running jobs to block quick ones

- AWS TImestream
  - Time Series DB - good to store/analyze trilion records per day
  - Most recent data kept in memory, older stored
  - Usage: IoT, Analytic

- AWS Athena
  - Performance can be increased by:
    1. Use columnar data - created by glue or so, parquet or OCR files are good
    2. Compress data
    3. Partition data on S3 to folders
    4. Use bigger files
  - Very powerful is federated queries - data source connector is located on Lambda, collects data from various sources and store back to S3

- SSM
  - Automation is done through SSM Automation, can be invoked by Event Bridge
  - Supported by Windows and Linux and Mac
  - Patching is done by following steps:
    1. Define a patch baseline
    1. Define Patch Groups and add items based on tags
    1. Define MW and add groups to it, schedule it, and so
    1. Add AWS-RunPatchBaseline Run command to tasks of the MW
    1. Monitor Patch Compliance through SSM Inventory
- AWS CloudMap - Service discovery tool, register backends and frontend can ask Cloudmap to provide list, good if backend change IP or version, ...
- App Sync = GraphQL - better data retrieval, filter whats needed - supported by websockets or MQTT

- Data Migration 6x R
  - Rehost - lift and shift
  - Replatform - use RDS instead of Instance DB
  - Rearchitect - change application and use cloud native services
  - Repurchase - drop some items and buy other, example move to Saas
  - Retire - retire old unused things, more secure and cost savings
  - Retain - decide to not go to the cloud

- Storage Gateways
  - S3 File Gateway - S3 backed normal NFS server - not using Glacier as option
  - FSx File Gateway - Native SMB support for onPrem Windows servers + support frequently used cache, backed by FsX Samba
  - Volume Gateway - iSCSI interface backed by S3, Cached - most frequently used stored `or` Stored - entire data set onPrem and scheduled uploads
  - Tape Gateway - iSCSI backed by Tape S3 Storage

- SnowFamily - OpsHub - GUI to run on PC for Swnow Family management
  - Snowcone - 8TB HDD or 14TB SSD - Datasync indcluded - no bateries included
  - Snowball - 80TB (Storage optimized) - 42TB (Compute optimized)
  - Snowmobile - < 100PB - huge data movement up to Exabyte

- AWS Fault Injection Simulator (FIS) - chaos engineering, used to randomly introduce problem (High CPU, EC2 down, ...) to verify resiliency