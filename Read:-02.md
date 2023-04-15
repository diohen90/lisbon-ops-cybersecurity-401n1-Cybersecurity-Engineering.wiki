# Cloud Security Principles and Frameworks



1. Explain the levels of abstraction in AWS to someone without a technical background.
* The instance abstraction allows you to have a computer but without it being physical, you don't need a physical space.
Basically we only need to have a laptop for example, and we can launch an extra computer through the internet without the need of having to buy real one.
* Think of a container as a portable box that contains everything an application needs to run, including the code, libraries, and dependencies. ECS provides a way to manage and orchestrate these containers, so they can be started, stopped, and scaled up or down based on demand.

Overall, container abstraction in AWS provides a way to package and deploy applications in a portable and consistent way, while ECS provides a way to manage and orchestrate those containers, making it easier to run and scale containerized applications.

* Think of a function like a mini-program that performs a specific task. With Lambda, users can write these functions and upload them to AWS. Whenever an event occurs, AWS will automatically spin up a serverless environment to run the function, and then shut it down when the task is complete.

Overall, function abstraction in AWS provides a way to run code without having to worry about servers or infrastructure. Lambda makes it easy to write and deploy functions that can be triggered by events, providing a simple and cost-effective way to build event-driven applications.


2. What are the control plane and data plane responsible for in container abstraction?

* Control plane is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers.
* Data plane is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. 
From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.

3. Where does AWS Lambda fall in the layers of abstraction, and what makes it so special?

* Lambda falls in the function abstraction, what makes it so special is the ability to just run a single function or code without using a full EC2 machine. We just upload our code to AWS, and it will figure it out how to run it at scale. 
We can invoke Lambda directly for example, via the Amazon API Gateway, but we can also trigger a Lambda function upon an event in another AWS service for example, an upload to Amazon S3 or a change in an Amazon DynamoDB table.