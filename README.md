# aws-transit-gateway-hands-on
This project demonstrates the manual creation and configuration of AWS Transit Gateway using the AWS Management Console.
## Objective

To understand how multiple VPCs communicate

Transit gateway used to connect multiple vpc and on premises networks through a central network hub.
Enables transitive routing between all connected networks
Transit gateaway has own route tabale decide where to send the traffic

## AWS Services Used

- Amazon VPC
- AWS Transit Gateway
- Transit Gateway Attachments
- Transit Gateway Route Tables
- Amazon EC2
- Security Groups

## Architecture



## Implementation Steps

### 1. Create VPCs

Create two VPCs with different CIDR blocks.

### 2. Create Transit Gateway

Create a Transit Gateway through AWS Console.

### 3. Create VPC Attachments

Attach both VPCs to the Transit Gateway.

### 4. Configure Route Tables

Configure Transit Gateway route tables,
associations, propagations and VPC routes.

### 5. Connectivity Testing

Test communication between EC2 instances
in both VPCs.

## Screenshots

### VPC Creation


### Transit Gateway Creation


### VPC Attachments


### Routing Configuration


### Connectivity Testing


## Learning Outcomes

- Understanding Transit Gateway architecture.
- Connecting multiple VPCs.
- Understanding route tables.
- Understanding associations and propagations.
- Troubleshooting VPC connectivity.

## Conclusion

Successfully documented the manual AWS
Transit Gateway implementation.
