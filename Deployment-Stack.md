This section details the stack used to deploy the Major Manager server
# Host Machine -[Amazon EC2](https://aws.amazon.com/ec2/) Instance
* The Major Manager server uses an EC2 instance running Ubuntu as it's host machine
* Amazon EC2 instances are widely used and therefore well documented. They are known for being reliable, scalable, secure, cost effective and easy to use
# Database Host - [ClearDB](https://www.cleardb.com/)
* The Major Manager server was initially hosted on a Heroku machine which integrated easily with the service provider [ClearDB](https://elements.heroku.com/addons/cleardb) to host our MySQL database. After migrating to an AWS instance, we elected to keep using ClearDB
* ClearDB was very easy to set up and has been very reliable
# DNS
* 
