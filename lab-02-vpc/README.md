# Lab 02 — Three-tier VPC with private-only workloads

Built from scratch with the AWS CLI. No "VPC and more" wizard, no Terraform —
every resource created and wired by hand to understand what each one does.

## Architecture

VPC `10.0.0.0/16` across two availability zones, three tiers:

| Tier    | eu-central-1a | eu-central-1b | Internet access        |
|---------|---------------|---------------|------------------------|
| Public  | 10.0.1.0/24   | 10.0.2.0/24   | via internet gateway   |
| App     | 10.0.11.0/24  | 10.0.12.0/24  | outbound only, via NAT |
| DB      | 10.0.21.0/24  | 10.0.22.0/24  | none                   |

A subnet has no "public" or "private" property. It is public only because its
route table has a `0.0.0.0/0` entry pointing at the internet gateway. The DB
subnets are isolated because they are associated with no custom route table at
all, so they fall back to the main table, which only has the `local` route.

## Access without SSH

The app instance has no public IP and its security group has zero inbound rules.
Access is through Session Manager: the SSM agent opens an outbound connection to
the Systems Manager service and keeps it open; my session is relayed down that
existing channel. Nothing connects inbound, so no port 22, no key pair, and no
bastion host. Every session is attributable to an IAM identity and logged in
CloudTrail.

## Breaking it on purpose

I deleted the single `0.0.0.0/0` route from the app route table. Outbound
traffic stopped immediately and the Session Manager connection dropped with
`TargetNotConnected`. Restoring the route brought both back. One line in a route
table was the difference between a working tier and an isolated one.

Deleting the NAT gateway without deleting the route that points at it leaves a
`blackhole` route — it stays in the table and silently drops packets.

## No-internet architecture

Second part of the lab: remove internet access entirely and keep the instance
manageable.

- Gateway endpoint for S3 — free, adds a prefix-list route to the route table.
- Interface endpoints for `ssm`, `ssmmessages` and `ec2messages` — each is an
  ENI with a private IP inside the subnet.
- `enableDnsHostnames` must be on, or private DNS does not resolve the service
  names to those private IPs and the agent keeps dialling the public endpoint.
- The endpoints need their own security group allowing 443 from the VPC CIDR.
  The instance SG stays empty, because the instance is the client here.

Result: route table contains only `local` and the S3 prefix list. The instance
registered as Online, listed S3 buckets, and both `curl` attempts to the public
internet timed out. Data exfiltration is not blocked by policy — there is simply
no route to anywhere else.

## Diagnostics rule

- Fast, explicit error (`AccessDenied`) — the request arrived. The problem is IAM.
- Silence until timeout — the request never arrived. The problem is routing.

Worth stating explicitly, because mixing these two up sends you looking in the
wrong layer for hours.

## Cost

Under $0.20 total. NAT gateway and interface endpoints are billed hourly and
were deleted at the end of each session; the VPC, subnets, gateways, route
tables and the S3 gateway endpoint cost nothing and were kept.

## What I would do differently in production

- One NAT gateway per AZ. A single NAT in 1a makes 1b depend on 1a surviving.
- Interface endpoints in both AZs for the same reason.
- Define all of it as code (CloudFormation or Terraform) instead of CLI calls.
- Scope the instance role tightly instead of attaching `AmazonS3ReadOnlyAccess`.
