**Member:** Muhammet Ali Topcu

**Group:** Group 1 - Disaster Response Platform

**Responsibilities:**
- Notification Entity and its Service Implementation and Database Table Creation.
- Enabling HTTPS with SSL/TLS certificate
- Updating Dockerfile and Creating docker-compose.yml
- Authorizing victims to be able to view resources
- Backend Null Check and Auth Errors Fix
- Backend CORS Error Fix
- AuthService Unit Test Fix
- Firebase Cloud Messaging Backend Implementation (Postponed)
- Handling the Notification Cases (Postponed)
- Set Up Jenkins for CI/CD Integration for Backend (Postponed)



**Main contributions:**

- Notification database relation is created in the database with relevant relations. In the code, there should be some points to send notification to the user. Some of them are covered, and in the future, there will be some other parts where the application will need to send notification, too.  
_Issues:_ [#396](https://github.com/bounswe/bounswe2023group1/issues/396)

- Enabled HTTPS with SSL/TLS certificate so that our application will provide security.  
_Issues:_ [#430](https://github.com/bounswe/bounswe2023group1/issues/430)

- Updated the Dockerfile. Created two separate Dockerfiles, one for local and one for remote deployment. In addition, created docker-compose.yml to run the application easily with one or two commands in the local.  
_Issues:_ [#431](https://github.com/bounswe/bounswe2023group1/issues/431) 

- Victims should be able to view resources on the map. So, for that endpoint, added that role to the authorized access list.  
_Issues:_ [#476](https://github.com/bounswe/bounswe2023group1/issues/476)  

- Backend Null Check and Auth Errors. In this issue, convertion from entity to dto was causing NullPointerException, fixed. In addition, since /error page is not authorized, the application was giving unauthorized access error. It is fixed, too.  
_Issues:_ [#478](https://github.com/bounswe/bounswe2023group1/issues/478)

- Bugfix Backend CORS Error. When frontend team wanted to send request from their local to our backend application that is deployed, they received CORS error. I fixed the issue with adding default CORS configuration.  
_Issues:_ [#484](https://github.com/bounswe/bounswe2023group1/issues/484)

- AuthService Unit tests were already written. After some part of the code changed, fixed the relevant points in the tests.  
_Issues:_ [#490](https://github.com/bounswe/bounswe2023group1/issues/490)  

- Firebase Cloud Messaging Backend Implementation API Integration would be done together with the Notification Service Implementation. However, since the mobile team postponed it and I need a token from them, I also postponed this implementation.  
_Issues:_ [#401](https://github.com/bounswe/bounswe2023group1/issues/401)

- Handling the Notification Cases. Postponed because of the same reason stated above.  
_Issues:_  [#427](https://github.com/bounswe/bounswe2023group1/issues/427)

- Set Up Jenkins for CI/CD Integration for Backend. Spent around 15 hours to succeed, but couldn't. So, we may continue to deploy our app manually with a bash script written by me. (Postponed)    
_Issues:_  [#446](https://github.com/bounswe/bounswe2023group1/issues/446)

**Management related significant issues:** 
- Enabling HTTPS with SSL/TLS certificate.
- Manual deployment of the backend after merged PRs.  
- Created API Documentation and provided the link to the API in the milestone report.    
_Issues:_  [#521](https://github.com/bounswe/bounswe2023group1/issues/521)  
- Contributed to writing our progress for our requirements in the milestone report.    
_Issues:_  [#520](https://github.com/bounswe/bounswe2023group1/issues/520)  
- Generated unit test report for backend and added in the milestone report. In addition, contributed to the test plan writing in docs.   
_Issues:_  [#522](https://github.com/bounswe/bounswe2023group1/issues/522), [#523](https://github.com/bounswe/bounswe2023group1/issues/523)


**Pull Requests:**
- PRs created by me:
  - Pull request for Notification Service and Database Implementation.  
  _PR_: [#400](https://github.com/bounswe/bounswe2023group1/pull/400)   
  _Issue:_ [#396](https://github.com/bounswe/bounswe2023group1/issues/396)  

  - Pull request for updating dockerfile and creating docker composeyml.   
  _PR_: [#441](https://github.com/bounswe/bounswe2023group1/pull/#441)   
  _Issue:_ [#431](https://github.com/bounswe/bounswe2023group1/issues/431)  

   - Pull request for giving victims authorization to view resources.  
  _PR_: [#477](https://github.com/bounswe/bounswe2023group1/pull/#477)  
  _Issue:_ [#476](https://github.com/bounswe/bounswe2023group1/issues/476)  

   - Pull request for Backend Null Check and Auth Errors Fix.  
  _PR_: [#479](https://github.com/bounswe/bounswe2023group1/pull/#479)  
  _Issue:_ [#478](https://github.com/bounswe/bounswe2023group1/issues/478)  

   - Pull request for CORS Configuration.  
  _PR_: [#489](https://github.com/bounswe/bounswe2023group1/pull/#489)  
  _Issue:_ [#484](https://github.com/bounswe/bounswe2023group1/issues/484)  

   - Pull request for unit test fix for AuthService class.  
  _PR_: [#494](https://github.com/bounswe/bounswe2023group1/pull/#494)  
  _Issue:_ [#490](https://github.com/bounswe/bounswe2023group1/issues/490)  

- PRs reviewed and merged by me:
  - Merged pull request for Finalizing Request.  
  _PR_: [#387](https://github.com/bounswe/bounswe2023group1/pull/387)  
  _Issue:_ [#377](https://github.com/bounswe/bounswe2023group1/issues/377)  

  - Merged pull request for Resource API Enhancement.  
  _PR_: [#393](https://github.com/bounswe/bounswe2023group1/pull/393)  
  _Issue:_ [#376](https://github.com/bounswe/bounswe2023group1/issues/376)  

  - Merged pull request for Get update profile.  
  _PR_: [#448](https://github.com/bounswe/bounswe2023group1/pull/448)  
  _Issue:_ [#447](https://github.com/bounswe/bounswe2023group1/issues/447)  

  - Merged pull request for Entities to dto.  
  _PR_: [#455](https://github.com/bounswe/bounswe2023group1/pull/455)  
  _Issue:_ [#454](https://github.com/bounswe/bounswe2023group1/issues/454)  

  - Merged pull request for Add creation date to dtos.  
  _PR_: [#471](https://github.com/bounswe/bounswe2023group1/pull/471)  
  _Issue:_ [#470](https://github.com/bounswe/bounswe2023group1/issues/470)  

  - Merged pull request for Location Improvement.  
  _PR_: [#492](https://github.com/bounswe/bounswe2023group1/pull/492)  
  _Issue:_ [#392](https://github.com/bounswe/bounswe2023group1/issues/392)  


**Additional information:** 
- Above, Enabling HTTPS with SSL/TLS certificate, updating Dockerfile and creating docker-compose.yml, Set Up Jenkins for CI/CD Integration for Backend issues were not planned. 2 of them implemented successfully, but the last one couldn't. We may continue to deploy our app manually.  
