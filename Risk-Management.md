## Brief
This section contains some of the challenges we came across as well as potential solutions we thought of. It acts as a support for infrastructures we use and fall back/suggestions if part of the framework need to be changed in the future.
 
## Risks Log
Task: Upload exported .graphml produced by Jenkins to AWS S3

Risk: AWS does not provide direct linkage from S3 to Jenkins

Level: Medium

Plan: Like the export from Neo4j to Gephi issue we had before, we prepared two alternative solutions for the problem
* Use Jenkins plugin to upload files to S3 ([Opensource plugin](https://github.com/jenkinsci/s3-plugin))
* Use AWS bash support to upload file to S3 through Jenkins by executing certain bash script

Current Solution: Bash script is easier and worked for us, we are currently using bash script for upload to S3
 
---
 
