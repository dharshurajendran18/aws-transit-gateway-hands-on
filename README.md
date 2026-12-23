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

Go to VPC → Transit gateway attachments → Create transit gateway attachment.

Select Transit gateway ID: MyTransitGW.

Choose Attachment type: VPC.

Select the VPC (Dev-VPC, Test-VPC, Prod-VPC) and its corresponding private subnet (10.0.1.0/24, 10.1.1.0/24, 10.2.1.0/24).

Repeat for all three VPCs and wait until each attachment shows Available.

Create transit gateway attachment
Field	Value
Name tag	Dev-TGW-Attachment
Transit Gateway ID	My-Transit-Gateway
Attachment type	VPC
VPC ID	Dev-VPC
Subnet AZ	Your selected AZ
Subnet	Dev-Private-Subnet
<img width="350" height="244" alt="image" src="https://github.com/user-attachments/assets/fb9e55ce-f3dc-4931-8b96-ec6334c0d01c" />


### 4. Configure Route Tables

Configure Transit Gateway route tables,
associations, propagations and VPC routes.

### 5. Connectivity Testing

Test communication between EC2 instances
in both VPCs.



## Learning Outcomes

- Understanding Transit Gateway architecture.
- Connecting multiple VPCs.
- Understanding route tables.
- Understanding associations and propagations.
- Troubleshooting VPC connectivity.
- 
**Cleanup (Avoid Ongoing Charges)**

Transit Gateways incur hourly charges per attachment and data processing fees. Clean up in this order when finished:

Terminate test EC2 instances (dev server and test server).

## Conclusion

Successfully documented the manual AWS
Transit Gateway implementation.
