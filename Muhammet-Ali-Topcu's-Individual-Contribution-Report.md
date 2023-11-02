**Member:** Muhammet Ali Topcu

**Group:** Group 1 - Disaster Response Platform

**Responsibilities:**
- Deciding the tech stack that will be used throughout the project in the backend development.
- Resetting the branches on Github and making a convention on how to open issues and create branches from them.
- Reviewing the Project Timeline for backend.
- Creating the initial backend structure.
  - Implementation of logging mechanism for backend.
  - Implementation of Swagger API Documentation.
  - Creation of the folder which keeps project environment variables and storing in a folder that is ignored while pushing to Github.
  - Implementation of the 3-layered architecture(Controller-Service-Repository)
- Reviewing the class diagrams and designing the database relations with Furkan and Volkan.
- Implementation of database relations in the code.
- Implementation of Authentication and Authorization mechanism. (Includes AuthService and UserService and many other configuration-related classes.)
- Initial implementation of CategoryTree.
- Writing unit tests for the service layer classes that are written by me. (AuthServiceTest, UserServiceTest, and CategoryTreeNodeServiceTest)
- Dockerizing the backend, pushing to DockerHub and deploying the application on AWS.


**Main contributions:**

- We decided the backend tech stack with our backend team through discussion. We chosed Java and Spring Boot framework, PostgreSQL as database since most of the backend team are more familiar with these technologies.  
_Issues:_ [#247](https://github.com/bounswe/bounswe2023group1/issues/247)

- Resetting the branches on Github and making a convention. We need a convention to manage our branches so that we can later find relevant branches easier in case of need.  
_Issues:_ [#263](https://github.com/bounswe/bounswe2023group1/issues/263)

- Reviewing the Project Timeline for backend. Mostly, Furkan and Volkan contributed for this phase. I reviewed later with them.  
_Issues:_ [#260](https://github.com/bounswe/bounswe2023group1/issues/260) 

- Creating the initial backend structure. (Includes subsections as described above, but single issue for all of the work done.). I created a configuration folder which is given in the application from environment variables. The folder includes 2 folders: conf and logs. conf folder includes a text file which includes application properties. Other folder named as logConf.xml includes the xml-based configuration for logging mechanism (where to log, how to log, where to store the log files that exceeds the limit provided for them). logs folder includes the current log of the application and older ones. Lastly, I implemented Swagger API Documentation and made it accessible to all users with disabling the authorization for that endpoint.  
_Issues:_ [#255](https://github.com/bounswe/bounswe2023group1/issues/255)  

- Reviewing the class diagrams and designing the database relations with Furkan and Volkan. We reviewed the class diagram together and later, Volkan fixed some ambiguous points. In addition, since I implemented the Authentication/Authorization part and changed some points, I edited the previous Sequence diagram for registration/login process.   
_Issues:_ [#242](https://github.com/bounswe/bounswe2023group1/issues/242), [#243](https://github.com/bounswe/bounswe2023group1/issues/243), [#244](https://github.com/bounswe/bounswe2023group1/issues/244)   
_Links:_ [Sequence Diagrams](https://github.com/bounswe/bounswe2023group1/wiki/Sequence-Diagrams), [Class Diagrams](https://github.com/bounswe/bounswe2023group1/wiki/Class-Diagrams)

- Implementation of Authentication and Authorization mechanism. There are 5 roles in our project: Admin, Victim, Responder, Facilitator and Coordinator. For registration, we should get the minimum information required, so I chosed Victim as the default role for the users registered to the system. Later, since other roles are more available to give extra information, they can request for other roles and their roles could be given to them if they are eligible for that role. On backend, we have JWT-based authentication and role-based authorization.  
_Issues:_ [#273](https://github.com/bounswe/bounswe2023group1/issues/273)

- Initial implementation of CategoryTree. CategoryTree will be used for the classification of resources, needs and requests. So, it should be carefully designed. I created the inital tree implementation but not finalized yet. We will store the tree in our database.  
_Issues:_ [#297](https://github.com/bounswe/bounswe2023group1/issues/297)  

- Writing unit tests for the service layer classes that are written by me. (AuthServiceTest, UserServiceTest, and CategoryTreeNodeServiceTest)  
_Issues:_ [#318](https://github.com/bounswe/bounswe2023group1/issues/318), 
[#321](https://github.com/bounswe/bounswe2023group1/issues/321), 
[#328](https://github.com/bounswe/bounswe2023group1/issues/328)  

- Dockerizing the backend, pushing to DockerHub and deploying the application on AWS.  
_Issues:_  [#281](https://github.com/bounswe/bounswe2023group1/issues/281)  
_Links:_ [DockerHub Repository](https://hub.docker.com/repository/docker/alitpc2525/resq/general)  
[Backend Swagger API deployed on AWS](http://api.resq.org.tr/resq/api/v1/swagger-ui/index.html) (Hosting implemented by Ilgaz Er.)


**Management related significant issues:** 
- Initial backend structure implementation.
- Deployment of the backend.  
(Since both include coding part, they are included above.)

**Pull Requests:**
- PRs created by me:
  - Pull request for initial backend setup.  
  _PR_: [#272](https://github.com/bounswe/bounswe2023group1/pull/272)  
  _Issue:_ [#255](https://github.com/bounswe/bounswe2023group1/issues/255)  

  - Pull request for implementation of Authentication and Authorization.  
  _PR_: [#274](https://github.com/bounswe/bounswe2023group1/pull/#274)  
  _Issue:_ [#273](https://github.com/bounswe/bounswe2023group1/issues/273)

   - Pull request for implementation of database design.  
  _PR_: [#287](https://github.com/bounswe/bounswe2023group1/pull/#287)  
  _Issue:_ [#259](https://github.com/bounswe/bounswe2023group1/issues/259)

   - Pull request for Dockerfile implementation and deployment.  
  _PR_: [#308](https://github.com/bounswe/bounswe2023group1/pull/#308)  
  _Issue:_ [#281](https://github.com/bounswe/bounswe2023group1/issues/281)

   - Pull request for implementation of getting user info endpoint.  
  _PR_: [#315](https://github.com/bounswe/bounswe2023group1/pull/#315)  
  _Issue:_ [#314](https://github.com/bounswe/bounswe2023group1/issues/314)

   - Pull request for unit tests for UserService class.  
  _PR_: [#319](https://github.com/bounswe/bounswe2023group1/pull/#319)  
  _Issue:_ [#318](https://github.com/bounswe/bounswe2023group1/issues/318)

   - Pull request for unit tests for AuthService class.  
  _PR_: [#325](https://github.com/bounswe/bounswe2023group1/pull/#325)  
  _Issue:_ [#321](https://github.com/bounswe/bounswe2023group1/issues/321)

   - Pull request for unit tests for CategoryTreeService class.  
  _PR_: [#336](https://github.com/bounswe/bounswe2023group1/pull/#336)  
  _Issue:_ [#328](https://github.com/bounswe/bounswe2023group1/issues/328)

- PRs reviewed and merged by me:
  - Merged pull request for Design API for responder functionalities.  
  _PR_: [#304](https://github.com/bounswe/bounswe2023group1/pull/304)  
  _Issue:_ [#296](https://github.com/bounswe/bounswe2023group1/issues/296)  

  - Merged pull request for Design API for victim functionalities  
  _PR_: [#305](https://github.com/bounswe/bounswe2023group1/pull/#305)  
  _Issue:_ [#283](https://github.com/bounswe/bounswe2023group1/issues/283)



**Additional information:** 
- Above, getting user info endpoint was not in our plan, but I implemented since our mobile team requested.  
- In addition, deployment of the backend application was not assigned to me at first. Later, since it was compulsory, I self-assigned the task and completed.




