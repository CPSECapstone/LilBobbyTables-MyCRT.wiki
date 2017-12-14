# Deployment Diagram
![deployment diagram](https://user-images.githubusercontent.com/9324880/33972167-58c08d68-e031-11e7-8113-39390eddff8d.png)

The deployment diagram outlines the major components involved in our system. Since MyCRT is being distributed as an open source solution, it is up to the users to create and configure the system for their own use. As a result, this architecture is just a suggestion, and the code is being developed with this type of deployment and AWS in mind.

All of the grey components and the yellow EC2 instance are AWS resources that the customer will configure, and all of the other colored components are the software entities that we are developing as part of MyCRT.

MyCRT is centered around the MyCRT Service, which hosts HTTP and REST interfaces and launches Capture and Replay programs as child processes. The REST API is consumed by either a CLI client, JavaScript browser client, or any other custom client made by the user. The Captures and Replays are their own processes since they will require long period of time to complete and we don't want them slowing down the MyCRT Service. 

The grey box on the top represents the minimum AWS rescue configuration required for the service to run, and the bottom boxes will exist for each environment that the user configures.