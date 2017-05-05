## Setting up HPI on AWS

![](https://github.com/tsgrp/HPI/blob/master/wiki-images/aws/AWS%20-%20Page%201.png)

1. Register your domain with AWS or allow AWS to manage the domain in Route 53

1. Fire up your Tomcat/Alfresco instance on port 8080 as usual on an EC2 instance (only port 8080 needs to be opened up, and it should ONLY be open from the load balancer instance, NOT open to the world). This protects the surface area of any external access.

1. Create a certificate in the "Certificate Manager" that includes the domain/subdomain you are using (wildcard certificate works as well).

    ![](https://github.com/tsgrp/HPI/blob/master/wiki-images/aws/2017-04-21%2014_30_11-AWS%20Certificate%20Manager.png)

1. Create a new ELB with the following configurations:

    ![](https://github.com/tsgrp/HPI/blob/master/wiki-images/aws/2017-04-21%2014_15_16-EC2%20Management%20Console.png)

    - 443 port listener to forward to your target group (Tomcat running on port 8080 on your EC2 instance)
    
    ![](https://github.com/tsgrp/HPI/blob/master/wiki-images/aws/2017-04-21%2014_22_43-EC2%20Management%20Console.png)

1. Configure Route53 with a rule to forward your sub-domain to the ELB instance in front of your application.

    ![](https://github.com/tsgrp/HPI/blob/master/wiki-images/aws/2017-04-21%2014_00_04-Route%2053%20Management%20Console.png)