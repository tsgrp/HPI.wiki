## Setting up HPI on AWS

1. Register your domain with AWS and/or configure AWS to manage the domain in Route 53

1. Fire up your Tomcat/Alfresco instance on port 8080 as usual on an EC2 instance

1. Create a certificate in the "Certificate Manager" that includes the domain/subdomain you are using (wildcard certificate works as well).


1. Create a new ELB with the following configurations:
    - 443 port listener to forward to your target group (Tomcat running on port 8080 on your EC2 instance)

1. Configure Route53 with a rule to forward your sub-domain to the ELB instance in front of your application.


1. 