# **Introduction to OCI Data Science** 



##### **What is OCI Data Science**

OCI Data science is a cloud service focused on serving data scientists through out the Machine Learning lifecycle by proving python and open source.



##### **Core principles of OCI Data Science:**

***1)Accelerated:*** It accelerates the computing power by providing a separate infrastructure, since working on local computer have limited computing power and it is accelerated by the OCI

***2)Collaborative:*** Team can work together allowing reproducibility and sharing of work within the organization or team

***3)Enterprise-Grade:*** fully managed platform without the need of security worries and is completely suitable to the enterprise level



##### **Data Science Features and Terminologies:**

***1)Projects:*** are the containers that enable teams and supports collaborative environment to store data science assets such as notebook sessions and models. A tenancy can have many no of projects as needed without any limits.



***2)Notebook Sessions:*** are the environment where data scientists team work which provides Jupyter lab and open source libraries and have the ability to install necessary libraries. Jupyter lab is an interactive environment where we can code.



***3)Conda environments:*** is an open source environment or package management system for python programs. It can easily create, load and switch between the environments. It is used in data science to install and manage the packages in their dependencies.



***4)ADS( Accelerated Data Science SDK):*** is a python library for data science. It automates many tasks in Machine learning life cycle including training, evaluating and explaining the model.



***5)Models:*** mathematical representation of the data and business.



***6)Model catalog:*** it is a centralized repository to store, track, share and manage these models. A stored model includes the metadata and provenance including the git related information and the scripts . Models stored in this model catalog can be shared across the team and can be loaded back into the notebook sessions.



***7)Model deployments:*** Used to deploy models on HTTP endpoints on managed infrastructure and this HTTP endpoints are flexible.



***8)Jobs:*** OCI Jobs enable to define and run repeatable machine learning tasks on fully managed infrastructure.





##### **ADS(Accelerated Data Science Software Development Kit)**



**ADS is designed by data scientists for data scientists to help throught the ML life cycle. There are two types of ADS:**

1)Publicly available on github and PYpi

2)has some special features which is available on OCI that has the machine learning and auto machine learning explanability.



**Ways to access ADS SDK**

1)Conda environments

2)Local computer installation



##### **Features of ADS:**



**1)Connect to data sources:** Data is stored in multiple locations and to perform that data science tasks we need to have access to all those data sources. ADS provides a way to connect to all the different kinds of data 

&nbsp;*i)Local storage(Block storage):* stored within the notebook session

&nbsp;*ii)Object storage:* stored somewhere else can be accessed in the ADS

&nbsp;*iii)Oracle Database:* data stored in the Oracle DB can be accessed keeping the data safe within the DB

&nbsp;*iv)Third party cloud providers:* data can also be accessed from third parties such as azure cloud, AWS etc

&nbsp;*v)MongoDB and no SQL database instance:* non relational database

&nbsp;*vi)OCI Big data service:* connection to BDS without having to copy to local storage

&nbsp;*vii)HTTP(s) sources:* access to web data



**2)Data visualization:** visualization of data and reusing it in different models.

**3)Feature engineering:** transforms existing features into new ones to improve ML model quality 

**4)Model training:** Automates the entire training of the model since it has the AutoML explainability

**5)Model evaluation:** evaluation and comparing the models with each other providing different metrics and charts, supports binary and multinomial classification and regression

**6)Model Interpretation and explainability:** anyone can trust a model if they understand how the model is working and predicting the tasks, so interpreting the model is essential, ADS provides the ability of interpretation and local, global explainability.

**7)Model Deployment:** it is a complex task for any data scientists to deploy the models, so ADS provides a ads.model.framework to deploy the models in a secure way and even it also integrates with OCI logging so, everything is logged and known what is happening in the model predictions and how the model is responding.





##### **Tenancy configuration basics:**



*1)Assigns users to groups*

*2)Create dynamic groups*

*3)Create policies for accessing*



**Compartments:** logical grouping of resources that can be accessed by only specific groups those having permissions 

*How to create a compartment:*

1)Go to identity and select compartments

2)Click create a compartment

3)Enter name, description and click create compartment 



**Dynamic groups:** have the resources that matches the rules, and users are dynamically changed the groups 

**Policies:** are applied to groups and compartments to mention the access of data 

**Syntax:**

Allow group <groupname> to <verb><resourcetype> in compartment <compartmentname>

where group name is the name of group or dynamic group, verb is level of access, resource type is the type of resource need to be accessed and compartment name 

verb is the level of access that includes inspect, read, use and manage



**What does the Data Science service template create?(Tenancy configuration with OCI Resource manager)**

1)User group

2)Dynamic group

3)Policy



**Running the ORM stack**

1)Create the stack

2)Create template

3)Select compartment

4)Run the stack

5)Add users to groups



We can not only configure the tenancy by using Resource manager we can also configure using the terraform script from GitHub



##### **Cloud Networking Components**

*1)Virtual cloud network(VCN)*

*2)Subnets*

*3)Virtual Network Interface card(VNIC)*

*5)Dynamic routing Gateway*

*6)Service gateway*



Cloud Infrastructure has a VCN which contains the subnets that are subdivisions of VCN. each subnets have VCIN that has the same root table as the subnets. and Dynamic gating routeway is used to connect with on premises data. Service gateway is used to connect with OCI services

##### 

##### **Two types of networking** 

***1)Default networking:*** we are using the default routers NAT gateway to connect to public resources and Service gateway to connect with the OCI services. So this is the fastest approach to connect with public resources or OCI services.

***2)Custom networking:*** additionally using Dynamic routing gateway to connect to the repositories and other data



**Why authentication in Data Science?**

As we work on data science, we create and deploy models as part of it we need to have access to the OCI services which can be achieved by APIs, So to have access to this authentication is necessary.



**What are resource principals?**

Resource principals are feature of IAM that enables resources to be authorized principal actors that perform actions on service resources.

Secure, practical, explicit and Cached





