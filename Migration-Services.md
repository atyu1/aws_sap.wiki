# Migration Strategies - 6R

# Migration Services in AWS

## AWS Database Migration Service

## AWS Application Discovery Services
- Helps to automatically scan and gather info about DC
- Collects advanced info like server utilization and so ... important for migrations
- `Agentless` can be deployed as dedicated VM (ova for Vmware) and collects VM inventory and performance history
- `Agent Based` can be deployed into OS and collect much more granular info (System Info, Process list and utilization, Configs,...)
- Reports as CSV to S3 or push to Migration Hub
- Athena can also query the results as it is on S3 ... Visualize with QuickSights

## AWS Application Migration Service (MGN)
- Help and simplify 'lift an shift' applications into AWS
- Converts Physical/Virtual servers to run natively in AWS
- Supports wide range of OS and DBs
- Continuous replications into staging deployment - failover to production is needed if reviewed
- Minimal Downtime, reduced cost and easier migration

## AWS Elastic Disaster Recovery (DRS)
- Quickly and Easily recover physical/virtual servers into the cloud
- Helps to protect most critical applications like SAP
- Very similar to MGN
- Same applies, failover is needed to production within minutes
- It can failover back to on prem if all good

## AWS Migration Evaluator
- Building Data Driver Business Case for Migration
- Can use Agents to collect data and create report
- Collect snapshots, usage, utilization,...
- Helps to analyze current state and compare with target state to create migration plan
- Data can be source from Agent or Import based on Templates and manual filling the info