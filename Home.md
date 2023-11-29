Welcome to the AWS wiki!
EC2 user data for Install & Enable httpd

#!/bin/bash
#install httpd
yum install -y httpd
systemctl start httpd
systemctl enable httpd

#Create HTML file and print "hello world" & IP address of EC2

echo "<h1> Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
