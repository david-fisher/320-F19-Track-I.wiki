# **Naked Armadillo Death Squad (NADS)**

## **Goal** - Cloud Support/Lambda Integration

Chinmay Patil _(Project Manager)_

Alisa Kotliarova _(Team Leader)_

Kinsley Aikeins _(Customer Liaison)_

Sam Benet _(Integration Liaison)_


## AWS General Diagram
![AWS General Diagram](https://user-images.githubusercontent.com/22923437/77573244-c2337480-6ea6-11ea-9137-6a89b2aebc6c.gif)
* The front end is hosted on AWS CloudFront.
* The origin server for AWS CloudFront is hosted on AWS S3.
* The front end will communicate with the back end using AWS API Gateway.  AWS API Gateway will provide endpoints that can be used to reach Lambda functions.
* All data will be processed and provided by Lambda functions.
* In addition to being the origin server for the site, S3 will be used to store images.
* AWS RDS is where the database will live.  The database will store all other information, such as information about users and data from Hobonet.
* AWS EC2 will be used to host ML components.
* The client’s computer will be used as an SFTP server, which will receive data from HoboNet and send it to the backend through API Lambda.
