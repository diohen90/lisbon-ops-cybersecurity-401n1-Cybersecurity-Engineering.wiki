# Cloud Security Principles and Frameworks



1. Explain the levels of abstraction in AWS to someone without a technical background.

2. What are the control plane and data plane responsible for in container abstraction?

* Control plane is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers.
* Data plane is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. 
From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.

3. Where does AWS Lambda fall in the layers of abstraction, and what makes it so special?

* Lambda falls in the function abstraction, what makes it so special is the ability to just run a single function or code without using a full EC2 machine. We just upload our code to AWS, and it will figure it out how to run it at scale. 
We can invoke Lambda directly for example, via the Amazon API Gateway, but we can also trigger a Lambda function upon an event in another AWS service for example, an upload to Amazon S3 or a change in an Amazon DynamoDB table.