### How can one host within a VPC any services that need to be public?
- To host services within a VPC that need to be public, configure a public subnet within the VPC and associate it with a route table directing traffic to an Internet Gateway. Deploy the services in this public subnet, assigning public IP addresses or leveraging a Network Address Translation (NAT) gateway for outbound internet access. Finally, adjust security groups and network ACLs to allow necessary inbound and outbound traffic.
### What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
- AWS, Google Cloud Platform, and Microsoft Azure
### What are the trade-offs of using a VPC vs traditional infrastructure?
- Using a VPC offers scalability, flexibility, and security benefits but may involve increased complexity and potentially higher costs compared to traditional infrastructure. Traditional setups provide more direct control but can be less agile and may lack the automated features inherent in cloud-based VPCs.
(*) source: https://chat.openai.com/c/54eddb75-3e27-4f27-bd58-78b367a7a96d
### Things I want to know more about
- VPC