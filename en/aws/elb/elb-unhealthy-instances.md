# AWS / ELB / ELB Unhealthy Instances

## Quick Info

| | |
|-|-|
| **Plugin Title** | ELB Unhealthy Instances |
| **Cloud** | AWS |
| **Category** | ELB |
| **Description** | Ensures that AWS ELBs have healthy instances attached |
| **More Info** | ELBs should have healthy instances attached to ensure proper load balancing and availability. The status of the instances that are healthy should be InService. |
| **AWS Link** | https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-healthchecks.html#check-instance-health |
| **Recommended Action** | Investigate and resolve the health issues of the instances attached to the ELB. |

## Introduction

A Classic Load Balancer distributes incoming traffic across its registered EC2 instances and routes requests only to instances that pass its health checks. Instances that fail the health check are marked `OutOfService` and stop receiving traffic, which can result in degraded performance or service disruptions.

## Prerequisites

- Permission to view and modify Classic Load Balancers and their registered EC2 instances.

## Remediation Steps

#### Diagnose and remediate unhealthy instances

1. Open the [Amazon EC2 console](https://console.aws.amazon.com/ec2/).
2. Select the AWS Region containing the affected load balancer.
3. Select **Load Balancers** under **Load Balancing**.
4. Select the name of the affected Classic Load Balancer to open its details page. </br> <img src="/resources/aws/elb/elb-unhealthy-instances/step1.png"/>
5. Select the **Target instances** tab.
6. Review the **Health status** and **Health status description** for each registered instance. </br> <img src="/resources/aws/elb/elb-unhealthy-instances/step2.png"/>
7. Take corrective action for each instance whose **Health status** is `Out-of-service`, using the following table.

| Cause | Corrective action |
|---|---|
| The application does not return `200 OK` on the health check port and path | Confirm the application is running on the instance. If the health check target is incorrect, select the **Health checks** tab, click **Edit**, update the settings, and click **Save changes**. |
| The health check request times out | Check the instance for high CPU or memory utilization. If required, increase the **Response timeout** in the health check settings or use a simpler health check page. |
| Traffic from the load balancer is blocked | Update the instance security group to allow inbound traffic from the load balancer security group on the listener and health check ports. Confirm that both ports are open on the instance. |
| The instance is stopped or no longer required | Start the instance. If the instance is no longer required, select **Manage instances** on the **Target instances** tab, deselect the instance, and click **Save changes**. |

## Verification Steps

#### Confirm instance health

1. Open the [Amazon EC2 console](https://console.aws.amazon.com/ec2/).
2. Select the AWS Region containing the remediated load balancer.
3. Select **Load Balancers** under **Load Balancing**.
4. Select the name of the remediated Classic Load Balancer.
5. Select the **Target instances** tab.
6. Confirm every registered instance displays `In-service` in the **Health status** column.
