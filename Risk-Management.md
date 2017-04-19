## Brief
This section contains some of the challenges we came across as well as potential solutions we thought of. It acts as a support for infrastructures we use and fall back/suggestions if part of the framework needs to be changed in the future.
 
## Risks Log
Task: Upload exported .graphml produced by Jenkins to AWS S3

Risk: AWS does not provide direct linkage from S3 to Jenkins

Level: Medium

Plan: Like the export from Neo4j to Gephi issue we had before, we prepared two alternative solutions for the problem
* Use Jenkins plugin to upload files to S3 ([Opensource plugin](https://github.com/jenkinsci/s3-plugin))
* Use AWS bash support to upload file to S3 through Jenkins by executing certain bash script

Current Solution: Bash script is easier and worked for us, we are currently using bash script for upload to S3
 
---
Task: Achieve compatibility across different operating systems 

Risk: The latest Gephi is not always so stable on Mac machine

Level: Medium

Plan: 
* Figure out the reason and solve this problem
* Before we can solve this problem, downgrade Gephi to an old version, which is more stable than the latest one.

Current Solution: Downgrade Gephi to an old version
 

## Risk Register
| # | Task | Threat|Consequence |Pre-Li| Pre-Se | Pre-Re| Risk Mitigation Program (RMP) | Post-Li | Post-Se | Post-Re|
|-|---|----|----|--|--|--|--------|----|---|----|
|R01|Demonstrate .graphml file in Gephi| No meaningful data presented ||M|H|H|Reworked the query and re-exported all the Neo4j databases.|
|R02|Make more Gephi features controlled by LeapMotion gesutres|Gephi source code does not provide detailed documentation or APIs.||M|M|M|* Investigate APIs provided Gephi Java Toolkit  (https://gephi.org/toolkit/) Current Solution: Learn Gephi Java Toolkit and Gephi source code.
|R03|Achieve compatibility across different operating systems|The latest Gephi is not always so stable on Mac machine||M|M|M|<ul><li>Figure out the reason and solve this problem</li><li>Before we can solve this problem, downgrade Gephi to an old version, which is more stable than the latest one</li><li>Current Solution: Downgrade Gephi to an old version</li></ul>|