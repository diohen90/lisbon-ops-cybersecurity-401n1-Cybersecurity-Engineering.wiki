# Cloud Security Principles and Frameworks

1. Credit Card Payments: PCI DSS – The Payment Card Industry Data Security Standard (PCI DSS) is a set of security standards covering all merchants processing credit or debit card payments. This set of standards aim to protect card users against credit card fraud and identity theft.
2. Healthcare: HIPAA – Health Insurance Portability and Accountability Act (HIPAA) protects individuals’ health-related information, among which are sections that directly pertain to information security.
3. Singapore: MAS-TRM – MAS-TRM stands for Monetary Authority of Singapore Technology Risk Management Guidelines. It is a set of guidelines and best practices developed by the Monetary Authority of Singapore (MAS) to help financial institutions manage their technology risks.
4. Malaysia: BNM-RMiT - BNM-RMiT stands for Bank Negara Malaysia Risk Management in Technology. It is a set of guidelines and best practices developed by Bank Negara Malaysia (BNM) to help financial institutions manage their technology risks.
5. Australia: APRA Prudential Practice Guide CPG 234 – Is a set of guidelines and best practices developed by the Australian Prudential Regulation Authority (APRA) to help financial institutions manage their IT risk.
6. EU: GDPR – Is a framework for organizations that process or store personal data of European Union citizens. The regulation requires organizations to obtain explicit consent from individuals to collect and process their personal data and to ensure that the data is collected and processed lawfully, fairly, and transparently.
7. ISO 27001 – The International Organization for Standardization (ISO) 27001 is the gold standard in information security and compliance. ISO developed the standard to help organizations protect their information according to best practices.
8. NIST Cybersecurity Framework – NIST developed their Cybersecurity Framework for compliance with U.S. standards such as the Health Insurance Portability and Accountability Act (HIPAA) and the Federal Information Security Management Act (FISMA) in mind. They especially emphasize the classification of assets according to business value and securing them accordingly.
9. CIS Controls – The Center of Internet Security (CIS) Controls are a set of open source, consensus-based guidelines that help organizations secure their systems. All controls go through a rigorous review process from various experts until they reach a consensus.
10. CSA STAR – The Cloud Security Alliance (CSA) Security Trust And Risk Assurance (STAR) is a comprehensive program for cloud security assurance. Having controls mapped to PCI DSS, ISO 27001, NIST, and ISACA COBIT, CSA STAR stores documentation of the security and privacy controls from major CSPs. 
11. AWS Well-Architected Framework – The AWS Well-Architected Framework provides AWS users a guide to effectively architect solutions in the cloud. It provides a consistent benchmark for architects and evaluators that can aid in evaluating cloud systems in AWS.
12. Google Cloud Architecture Framework – For organizations with workloads on the Google Cloud Platform (GCP), Google has provided its counterpart framework called the Google Cloud Architecture Framework. They have designed the framework in such a way that organizations can take note of the parts of the framework that most apply to their requirements.
13. Azure Architecture Framework – The Azure Architecture Framework provides a structured approach to cloud solution design, covering various aspects such as security, scalability, performance, availability, and cost optimization. It consists of five architectural layers: identity and access, networking, compute, data, and application. Each layer has its set of design principles and best practices.

# Cloud Security Alliance (CSA) 

![CSA](https://cloudsecurityalliance.org/assets/csa-logo-rgb-7205986140db2be90f2fc557eed37e218e95c2a09dd8c8aa831da9e68dcb3bdf.png)

* CSA is a non-profit organization that is dedicated to promoting best practices and educating individuals and organizations about security in cloud computing. The CSA was founded in 2008 and has since grown to become a global organization with thousands of individual and corporate members.

* The CSA provides a comprehensive framework for cloud security, known as the CSA Security, Trust & Assurance Registry (STAR). The STAR framework provides guidelines for assessing and documenting the security and compliance of cloud service providers. It includes a standardized questionnaire that cloud service providers can use to demonstrate their security and compliance practices.

* The CSA also offers various training and certification programs to help individuals and organizations develop the necessary skills and knowledge to secure their cloud-based environments. These programs cover topics such as cloud security fundamentals, cloud architecture, compliance, and risk management.

# CSA Cloud Controls Matrix (CCM)

* The CSA Cloud Controls Matrix (CCM) is a cybersecurity control framework for cloud computing.
* It is composed of 197 control objectives that are structured in 17 domains covering all key aspects of cloud technology. It can be used as a tool for the systematic assessment of a cloud implementation, and provides guidance on which security controls should be implemented by which actor within the cloud supply chain. The controls' framework is aligned to the CSA Security Guidance for Cloud Computing, and is considered a de-facto standard for cloud security assurance and compliance.


![CCM](https://cloudsecurityalliance.org/assets/research/ccm/domains-right-2113809468657dd62705f61a6a23dc785e766634b3f24a59f2b4fce1fdc9b00a.png)

# CSA Security Guidance for Critical Areas of Focus in Cloud Computing

* The cloud security best practices outlined in the Security Guidance for Critical Areas of Focus in Cloud Computing were crowdsourced by Cloud Security Alliance's community of security experts and can help you implement and adopt a cloud-native approach.
While the implementation details vary greatly depending on the specific cloud project, there is a relatively straightforward, high-level process for managing cloud security.

* Identify necessary security and compliance requirements and any existing controls.
* Select your cloud provider, service, and deployment models.
* Define the architecture.
* Assess the security controls.
* Identify control gaps.
* Design and implement controls to fill the gaps.
* Manage changes over time.


# Questions
1. Explain the levels of abstraction in AWS to someone without a technical background.
* The instance abstraction allows you to have a computer but without it being physical, you don't need a physical space.
Basically we only need to have a laptop for example, and we can launch an extra computer through the internet without the need of having to buy real one.
Think of a container as a portable box that contains everything an application needs to run, including the code, libraries, and dependencies. ECS provides a way to manage and orchestrate these containers, so they can be started, stopped, and scaled up or down based on demand.
Overall, container abstraction in AWS provides a way to package and deploy applications in a portable and consistent way, while ECS provides a way to manage and orchestrate those containers, making it easier to run and scale containerized applications.

* Think of a function like a mini-program that performs a specific task. With Lambda, users can write these functions and upload them to AWS. Whenever an event occurs, AWS will automatically spin up a serverless environment to run the function, and then shut it down when the task is complete.
Overall, function abstraction in AWS provides a way to run code without having to worry about servers or infrastructure. Lambda makes it easy to write and deploy functions that can be triggered by events, providing a simple and cost-effective way to build event-driven applications.

* Think of bare metal like a blank canvas that can be used to create anything you want. In AWS, bare metal instances provide users with access to physical servers, allowing them to run their applications on dedicated hardware with full control over the underlying resources.
AWS provides a service called the Elastic Compute Cloud (EC2) Bare Metal, which is a bare metal abstraction that allows users to provision and manage bare metal instances. These instances are like physical servers that have been abstracted into a virtualized environment, providing users with the flexibility to run any operating system, hypervisor, or software stack they want.


2. What are the control plane and data plane responsible for in container abstraction?

* Control plane is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers.
* Data plane is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. 
From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.

3. Where does AWS Lambda fall in the layers of abstraction, and what makes it so special?

* Lambda falls in the function abstraction, what makes it so special is the ability to just run a single function or code without using a full EC2 machine. We just upload our code to AWS, and it will figure it out how to run it at scale. 
We can invoke Lambda directly for example, via the Amazon API Gateway, but we can also trigger a Lambda function upon an event in another AWS service for example, an upload to Amazon S3 or a change in an Amazon DynamoDB table.