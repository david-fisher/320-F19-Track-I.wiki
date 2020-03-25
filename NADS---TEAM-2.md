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

## HoboNet
The existing method of streaming Hobolink data into the database with AWS Transfer was very costly, and unfortunately, the Transfer service as a whole is very costly.  We have worked on exploring different alternate options.  Below is a diagram of a cost analysis of other options we may have, along with a supplemental story to address this issue.  It appears that we will most likely be having an SFTP server running on the client’s computer as our solution.  Either way, we need a Lambda to take in this data, and so below the diagram is a diagram of the lambda along with the Hobonet-related table schemas.

### Local SFTP Server Story 
Paul wants to cheapen the costs of transferring the data provided by the Onset Weather Stations System (HoboNet) into the cloud storage (S3 bucket). Previously using AWS Transfer we were paying for keeping the endpoint open while transferring nothing which exploded costs. Using a local server for the Secure File Transfer Protocol (SFTP) transfers we can manage more control over the endpoint and schedule transfers specific to our data inflow. Adding in the server, it will serve as the first point of contact for the Hobodata and then will transfer it into an S3 bucket using a Lambda function to upload. The Lambda will be written to automatically read from a local server machine hosted on the UMass campus and then store data in the Hobodata folder in the S3.


### Hobonet Lambda Diagram
![Hobonet Lambda Diagram](https://user-images.githubusercontent.com/22923437/77578834-a6809c00-6eaf-11ea-970c-b2f3f1e344b6.gif)