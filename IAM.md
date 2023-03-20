- Principle of least privilege
- IAM Policy Language - Remeber: PARC

```
{
  "Statement": [{
    "Effect":"effect",
    "Principal": "principal",
    "Action: "action",
    "Resource": "resouce/arn",
    "Condition": {
        "condition": {"key":"value"}
      }
    }
  ]
}
```

## PARC
- P = Principal - entity that is allowed/denied, like some user (specify by ARN, avoid ${Account}
- A = Action - type of access which is allowed/denied like S3 list bucket
- R = Resource - resouce which the policy will act on
- C = Condition - condition which the access defined is valid - like it have the tag, region only and so

- Variables like ${Account} are allowed only in Condition - the rest is based on ARN

## Granting Access
### IAM Principals Policies
- Attach policies to IAM identitiess (users, group, roles)
- Managed Policies - standalone definition, attached to multiple principals
- Inline Policies - attached directly to single principal

### Resource Polisies
- Attached to various resource to get access and able to communicate with other resources
- Good for cross account access
- For example: S3 Bucke Policies, Lambda Policies, SQS Policies, ...

### Good To Know
- IAM ROLE is the only principal which have both: IAM Principal and Resource policy

## Restricting Access
### AWS Organizations Service Control Policies (SCP)
- Limit inside organization whats allowed
- Restrict powerful actions except for Admins
- Consolidated billing for services
- Can share reserved instances!
- Main account = Management Account, the rest are member accounts
- Management is the OU creator and NO SCP is applied

### IAM Permision Boundaries
- Limitation for maximum permission
- Allows developers to manage roles safely - restricted things are not allowed even if they forget to limit in IAM Principal policies
### VPC Endpoint Policies
- Ensure that all traffic remains inside VPC

### S3 - Block Public Access
- Ensure that buckets are not available publicly

## IAM Evaluation:
- SCP and Permission boundaries must always allow what we want to do
- For same Account access - Identity or Resource policy must allow
- For direct/cross account - Identity `and` Resource policy must allow
- Session policy - Session and Identity policy must allow

## Granting AWS Services Access
- Service Linked Roles - SLR - directly assigned roles - permissions and policies are pre-defined and cannot be changed - IAM Access Analyzer
- Service Roles - A role for service to perform actions on your behalf - EC2 or Lambda - supports custom modification of roles
- Requester permissions - it will use the user credentials to do actions - CloudFormation or KMS Encryption

## Tools
1. Find samples with AWS Managed policies or custom templates
2. Customize the policies or generate own by Policy Generator with IAM Access Analyzer
3. Custom policies can be validated with IAM Access Analyzer

## Policy Generator with IAM Access Analyzer
1. Run you application or task
2. Request policy from IAM access Analyzer
3. Check if working
4. Modify further 