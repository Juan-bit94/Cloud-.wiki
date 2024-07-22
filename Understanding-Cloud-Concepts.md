# Introduction 
This lesson covers cloud concepts and terminology. Cloud service providers have unique names for their offerings and the lesson will cover common troubleshooting methodology that applies to on-premises and cloud deployments. 

# Objective 
- Understand cloud concepts
- Understand cloud terms and concepts
- Understand the troubleshooting methodology

# Recognize Cloud Concepts 
The term "cloud" can have various meanings. We will cover the definition, the three primary cloud service models and the deployment models, and last we will talk about the shared security model. 

The definition of "cloud computing" involves five characteristics as defined by the National Institute of Standards and Technology (NIST). 

- On-demand self service: Consumers can provision resources as needed and automatically. 

- Broad network access: Services are available across the network from commonly available clients. 

- Resource pooling: The cloud service provider (CSP) pools resources in a multi- tenant model and adjusts resource allocation on an on-demand basis, and the specific distribution of hardware resources is abstracted from the consumer.  

- Rapid elasticity: Resources are provisioned and released to adjust for changes in demand and consumption. This process may be automatic or manual. 

- Measured service: Metering of resources is monitored, controlled, and billable. 

Cloud services consumers can provision services on an as-needed basis, without the need to work with the CSP directly. These resources might include additional compute power, additional storage, new websites, or even database services. The consumer can expand (or reduce) these services without the need for human assistance from the CSP. 

Client devices and traditional server deployments are able to access cloud based resources across the network. The network might include the local on premises network or the internet, or both. Cloud resources have the potential to be globally accessible. 

CSPs pool network, storage, and compute capabilities and then dynamically and automatically allocate those resources to consumers on an on demand basis. The consumers do not known (or care) where the resources might physically be located. The next time those services are used by the consumer, the resource locations might have changed. The CSP manages the resources and maximizes their use. 

Server resources in a traditional model are purchased as a capital expenditure, and whether or not those resources are efficiently utilized, their cost and capabilities are fixed. In some business models, resource needs change throughout the year. For example, retail demand is significantly higher during some parts of the year than others. With cloud based computing, resources are dynamically allocated, making for far more efficient utilization of those resources. Servers that might have been under utilized for most of the year no longer need to be purchased and maintained. 

CSPs meter the utilization of their resources. This metering permits more efficient and dynamic resource allocation. It also permits the CSPs to bill consumers accurately for exactly the quantity of resources consumed. 

# Understand Cloud Services Models
One of the simplest explanations of cloud services is the idea of offloading responsibility. In a traditional client server model, companies do not offload responsibility for their servers, storage, or networking. Instead, they purchase expansive, complex, and often proprietary hardware, hire a team of experts to manage that hardware, and cannot easily scale their investment as their business needs change. With the cloud, some or all of those responsibilities can be offloaded to a CSP. 

Cloud service models are initially divided into three types of solutions. These may be differentiated by what responsibilities are being offloaded. Many more cloud service models have since been defined, but these three best exemplify the primary aspects of cloud computing. 

- Software as a Service (SaaS): The consumer is being provided with the direct use of the software. Responsibility for the hardware where that software runs, the operating system upon which it runs, and the installation and patching of the software itself are all offloaded to the CSP. 

- Platform as a Service (PaaS): The service structure is the provided by the CSP. It is up to the consumer to populate that structure, manage it on a day to day basis, and assume responsibility for the content. Support for the hardware, as well as the service platform that hosts the content, is offloaded to the CSP. 

- Infrastructure as a Service (IaaS): The hardware infrastructure is provided to the consumer. The consumer assumes responsibility for all layers above that hardware. The CSP manages hardware failures, firmware updates, device drivers, and hardware compatibility. The consumer installs and manages the OS on top of the hardware as well as any services and applications that run above that OS. 

- Anything as a Service (XaaS): Anything as a service is a catch all phrase for technology solutions that are moved to the cloud. There are many IT-oriented examples, including database as a service (DBaaS), desktop as a service (DaaS), and containers as a service (CaaS). 

SaaS permits consumers to use the software provided by the CSP. The CSP retains responsibility for installing, configuring, maintaining, patching, and upgrading the software. The software is typically accessible from many client device platforms, such as phones, tablets, and traditional computers. 

The software is licensed for use by the consumer. Licensing is usually based on a subscription model, where only the number of deployments needed is purchased and paid for. SaaS licensing helps to make the cost management of software more streamlined and scalable. SaaS enjoys a very high adoption rate on the internet. The consumer may realize lower initial deployment costs, quicker deployments, and lower total cost of ownership expenditures over the software lifecycle by offloading the support and maintenance of the software to a service provider. 

SaaS is also operating system agnostic, meaning that organizations will rarely have to worry about the preferred OS platform of a given employee. The cloud-based software will also likely be available no matter what hardware platform employees might use. For example, in your organization you might have fifty employees using Microsoft Windows, fifty using Apple macOS, and fifty more using Ubuntu Linux. Your organization could deploy a SaaS solution such as Drop Box (cloud based storage) that supports all three OS. In a traditional non cloud implementation, it would be much harder to provide a centralized, policy managed, and scalable storage solution that supports all three OS. 

SaaS examples:

- Microsoft Office 365

- Google Apps

- Netflix 

target audience: End users 

PaaS scenarios provide the hardware, operating system, and necessary tools to consumers. The consumers then utilize the tools to manage their data on their own. The CSP is responsible for hardware support and OS support as well as platform maintenance. The consumer simply uses the platform within the scope of their own business needs. 

PaaS solutions are often aimed at developers and database administrators (DBAs). These individuals use the provided platform to develop whatever applications or database services are needed by the organization without having to fist build the platforms. PaaS solutions also scale quickly and easily, providing consistent development platforms as needs change. 

By offloading responsibility for the hardware and OS to the CSP, developers do not have to concern themselves with supporting the platform they are working on. Menial tasks, such as OS and application updates, hardware failures, and device drivers, are no longer a concern. For example, a DBA no longer has to request a server, install an OS, and then install a database platform such as Microsoft SQL Server or MariaDB. Those tasks have all been offloaded to the CSP. 

PaaS solutions typically support multiple development environments and programming languages. They also support development for all platforms, including phones, tablets, end user, workstations, and servers. 

PaaS examples:

- Google App Engine

- Heroku

- AWS ElasticBeanstalk

- Salesforce

target audience: Developers and DBAs 

IaaS offloads responsibility for hardware support to the CSP. Consumers are responsible for the management of virtual machines hosted on the CSP hardware infrastructure. The consumers install operating systems themselves, such as Microsoft Windows or Red Hat Enterprise Linux (RHEL), configure and patch the OSs, and install software. 

IaaS can be much more cost effective for consumers because they can deploy exactly the server platforms they need. IaaS also provides easy scalability, this may result in a significant reduction in capital expenditures for hardware and licenses. In a traditional infrastructure model, companies are required to predict server needs during a budget cycle and estimate the overall utilization of the services. Such a model makes it very difficult to be agile or efficiently utilize services in industries in which demand varies significantly throughout the year. The pay as you go model of IaaS means that organizations can pay for what they need no more and no less. 

Onsite servers also require a great deal of infrastructure support. Servers consume a lot of physical space, must be properly and reliably powered, must be continually cooled, and must be physically secure. All of these requirements mean significant operating expenditures for businesses. By offloading these costs to a CSP, businesses may save a great deal of money and time. 

IaaS examples:

- AWS EC2

- Microsoft Azure

- Digital Ocean

Target audience: IT admin 

  