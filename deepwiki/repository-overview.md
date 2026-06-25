# Repository Overview

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/aws-refarch-drupal`](https://github.com/rseshi1/aws-refarch-drupal)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:17 UTC

## Executive summary

`aws-refarch-drupal` is a **yaml project**. Based on static analysis of the codebase, it
implements YAML logic. This page summarizes *what* the repository does, *why* it exists, and its
*major components*.

- **What it does:** Implements yaml logic.
- **Why it exists:** Inferred from repository contents and the README (see
  excerpt below). This is a derived statement — confirm with the maintainers.
- **Major components:** 3 top-level component(s); see
  [Code Structure](code-structure.md).

## Business capabilities

- Capture documentation/reference material (no executable application code detected).

## Technology stack

| Layer | Detected technologies |
| --- | --- |
| Languages | YAML, PHP, Markdown |

## Major components

| Component (top-level dir) | Files |
| --- | --- |
| `templates` | 11 |
| `images` | 7 |
| `bits` | 2 |

## README (`README.md`) excerpt

# Running Drupal on AWS

This reference architecture provides a set of YAML templates for deploying Drupal on AWS using [Amazon Virtual Private Cloud (Amazon VPC)](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Introduction.html), [Amazon Elastic Compute Cloud (Amazon EC2)](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html), [Auto Scaling](http://docs.aws.amazon.com/autoscaling/latest/userguide/WhatIsAutoScaling.html), [Elastic Load Balancing (Application Load Balancer)](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html), [Amazon Relational Database Service (Amazon RDS)](http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html), [Amazon ElastiCache](http://docs.aws.amazon.com/AmazonElastiCache/latest/UserGuide/WhatIs.html), [Amazon Elastic File System (Amazon EFS)](http://docs.aws.amazon.com/efs/latest/ug/whatisefs.html), [Amazon CloudFront](http://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html), [Amazon Route 53](http://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html), [Amazon Certificate Manager (Amazon ACM)](http://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)  with [AWS CloudFormation](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html).

You can launch this CloudFormation stack, using your account, in the following AWS Regions:

| AWS Region Code | Name | Launch |
| --- | --- | --- 
| us-east-1 |US East (N. Virginia)| [![cloudformation-launch-stack](images/cloudformation-launch-stack.png)](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/new?stackName=Drupal&templateURL=https://s3.amazonaws.com/aws-refarch/drupal/latest/templates/aws-refarch-drupal-master.yaml) |
| us-east-2 |US East (Ohio)| [![cloudformation-launch-stack](images/cloudformation-launch-stack.png)](https://console.aws.amazon.com/cloudformation/home?region=us-east-2#/stacks/new?stackName=Drupal&templateURL=https://s3.amazonaws.com/aws-refarch/drupal/latest/templates/aws-refarch-drupal-master.yaml) |
| us-west-2 |US West (Oregon)| [![cloudformation-launch-stack](images/cloudformation-launch-stack.png)](https://console.aws.amazon.com/cloudformation/home?region=us-west-2#/stacks/new?stackName=Drupal&templateURL=https://s3.amazonaws.com/aws-refarch/drupal/latest/templates/aws-refarch-drupal-master.yaml) |
| eu-west-1 |EU (Ireland)| [![cloudformation-launch-stack](images/cloudformation-launch-stack.png)](https://console.aws.amazon.com/cloudformation/home?region=eu-west-1#/stacks/new?stackName=Drupal&templateURL=https://s3.amazonaws.com/aws-refarch/drupal/latest/templates/aws-refarch-drupal-master.yaml) |
| ap-southeast-2 |AP (Sydney)| [![cloudformation-launch-stack](images/cloudformation-launch-stack.png)](https://console.aws.amazon.com/cloudformation/home?region=ap-southeast-2#/stacks/new?stackName=Drupal&templateURL=https://s3.amazonaws.com/aws-refarch/drupal/latest/templates/aws-refarch-drupal-master.yaml) |

## Overview

![architecture-overview](images/aws-refarch-drupal-v20170713.jpg)

The repository consists of a set of nested templates which are run in order from the master template. Run the master template to create the entire stack, entering the appropriate parameters. Nested templates can be run individually in order, entering the appropriate input parameters for each stack.


## Steps to Run
To launch the entire stack and deploy a Drupal site on AWS, click on one of the ***Launch Stack*** links above or download the Master template and launch it locally.

#### Optional: Amazon Certificate Manager SSL/TLS Certificates

AWS Certificate Manager (ACM) is a service that lets you easily provision, manage, and deploy Secure Sockets Layer/Transport Layer Security (SSL/TLS) certificates for use with AWS services. SSL/TLS certificates provisioned through AWS Certificate Manager are free.

If you don't already have an SSL/TLS certificate for your domain name, it is recommended that yo

_…(truncated; see full README)_

