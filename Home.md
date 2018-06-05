Welcome to the AWSCloudFormationScripts wiki!

The intention of this repository is to store all the vital CloudFormation scripts that will be required by any AWS Solutions Architect throughout his career. The intention is not only to store the scripts but also the appropriate and restrictive permissions for it to work - acting like a true DevSecOps.  

Below are the scripts we have:

1. Creation of local IAM user with a Tenable AWS Connector policy attached to it, and also an access key to use programmaticaly. The created user does not have AWS console access since it is created to act as a service account. Note: The output of the Cloudformation stack is the Access key ID and the secret access key, so please delete the CloudFormation stack once the access key is securely copied. Deleting the stack would not delete the resources since 'retain' property is set for all stack resources. 

 