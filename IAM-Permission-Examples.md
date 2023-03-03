# Permission Examples

## Allow to see: EC2, LoadBalancing, CloudWatch Metrics
```
{
  "Version": "2012-10-10",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:Describe*",
      "Resource": "*"
    }, {
      "Effect": "Allow",
      "Action": "elasticloadbalancing:Describe*",
      "Resource": "*"
    }, {
      "Effect": "Allow",
      "Action": [
        "cloudwatch:ListMetrics",
        "cloudwatch:GetMetricStatistics",
        "cloudwatch:Describe*"
      ],
      "Resource": "*"
    }
  ]
}
```
## S3 Allow to Upload and Download Objects from bucket "newjohnyuser-magnesium"

```
{
  "Version":"2012-10-17",
  "Id": "S3-Magnesium-Upl-Down",
  "Statement": [
    {
      "Sid": "1",
      "Effect": "Allow",
      "Principal": {
        "AWS": ["arn:aws:iam::000000000000:user/newjohnyuser"]
      },
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": ["arn:aws:s3:::newjohnyuser-magnesium/*"]
    }
  ]
}
```