
# Software Requirements Specification for Disaster Response Platform
**Version**: 0.2.3

**Date**: 2023/04/08

**Prepared by** : 

   [Group 1](https://github.com/bounswe/bounswe2023group1)
* [Alperen Dağı](https://github.com/bounswe/bounswe2023group1/wiki/Alperen-Dağı)
* [Orkan Akısu](https://github.com/bounswe/bounswe2023group1/wiki/Orkan-Akısu)
* ~~[Cem Sarpkaya](https://github.com/bounswe/bounswe2023group1/wiki/Cem-Sarpkaya)~~
* [Çağrı Gülbeycan](https://github.com/bounswe/bounswe2023group1/wiki/Çağrı-Gülbeycan)
* [Elif Tokluoğlu](https://github.com/bounswe/bounswe2023group1/wiki/Elif-Tokluoğlu)
* [Furkan Bülbül](https://github.com/bounswe/bounswe2023group1/wiki/Furkan-Bülbül)
* [Harun Reşid Ergen](https://github.com/bounswe/bounswe2023group1/wiki/Harun-Reşid-Ergen)
* [Ilgaz Er](https://github.com/bounswe/bounswe2023group1/wiki/Ilgaz-Er)
* [Kübra Aksu](https://github.com/bounswe/bounswe2023group1/wiki/Kübra-Aksu)
* [Muhammet Ali Topcu](https://github.com/bounswe/bounswe2023group1/wiki/Muhammet-Ali-Topcu)
* ~~[Sezer Çot](https://github.com/bounswe/bounswe2023group1/wiki/Sezer-Çot)~~
* [Volkan Öztürk](https://github.com/bounswe/bounswe2023group1/wiki/Volkan-Öztürk)
* [Orkan Akısu](https://github.com/bounswe/bounswe2023group1/wiki/Orkan-Akısu)
* [Elif Tokluoğlu](https://github.com/bounswe/bounswe2023group1/wiki/Elif-Tokluoğlu)
* [Hüseyin Türker Erdem](https://github.com/bounswe/bounswe2023group1/wiki/Hüseyin-Türker-Erdem)

**Prepared for**:

Boğaziçi University - CMPE 352 Fundamentals of Software Engineering - Spring 2023

**Revision History**

| Name| Date | Reason for Change | Version | Issue
| -- | -- | -- | -- | -- |
| 1 | 2023/03/21 | Adding initial version | 0.1 | - |
| 2 | 2023/03/28 | Adding initial glossary | 0.2 | [73](https://github.com/bounswe/bounswe2023group1/issues/73) |
| 3 | 2023/04/02 | Adding user role: admin | 0.2.1 | [66](https://github.com/bounswe/bounswe2023group1/issues/66) |
| 4 | 2023/04/08 | Eliminating conflicts in requirements and formalizing according to SRS, Glossary revision | 0.2.2 | [79](https://github.com/bounswe/bounswe2023group1/issues/79) [88](https://github.com/bounswe/bounswe2023group1/issues/88) [113](https://github.com/bounswe/bounswe2023group1/issues/113) |
| 5 | 2023/04/10 | Resolving inconsistencies between mockups, use case diagrams and requirements. | 0.2.3 |[104](https://github.com/bounswe/bounswe2023group1/issues/104) [119](https://github.com/bounswe/bounswe2023group1/issues/119)|
| 6 | 2023/10/10 | Reviewing and enhancing requirements due to requirements language syntax and former feedback from the last semester. Inconsistencies are eradicated with overall design (mockups, diagrams), any ambiguities are eliminated with regards to the syntax of requirements for clear understanding. | 0.3 |[240](https://github.com/bounswe/bounswe2023group1/issues/240)|
| 5 | 2023/04/10 | Changes were made to address discrepancies and improve alignment between project requirements, mockup designs, and the web application, ensuring a more coherent and user-friendly system.
 | 0.3.1 |[..](https://github.com/bounswe/bounswe2023group1/issues/...)|

- **Account**: A personal profile created by a user to access the system's features and services.
- **Action**: A specific tasks or activities that need to be taken in response to a event.
- **Admin**: A user role responsible for the maintaining the system.
- **Automatic authentication**: A verification mechanism that automatically verifies a user's identity or credentials.
- **Ban**: A feature that blocks a user from accessing the system due to non-compliance with the system's policies or inappropriate behavior, including system abuse or misinformation.
- **Coordinator**: A user role responsible for managing and coordinating the response efforts. Coordinator is the user that has the most permissions.
- **Due date**: A deadline set for a task to be completed.
- **Event**: A specific occurrence or situation that requires action.
- **Facilitator**: A user role responsible for providing accurate information on the needs and situation of the victims and communities. Also verifies the actions that are conducted by responders.
- **Feedback**: Comments or suggestions given by the facilitator or responder about a specific action or task.
- **Information**: A knowledge or data that is communicated or received about a particular subject or event(A fire broke out, a hospital opened etc.).
- **Live statistics**: Statistics that admins can see. They include the number of users, the number of actions completed, in-progress, on-hold, etc.
- **Manual authentication**: A verification mechanism that requires a human to verify a user's identity or credentials.
- **Multilingual**: A system or platform that supports multiple languages.
- **Need**: A specific requirements or functionalities that are required to be included in the system.
- **Resource**: Refers to both labor(medical support, driving, etc.) and materials(food, clothing, tents, etc.).
- **Request**: A user-generated submission that requires a response or action from another user.
- **Responder**: A user role for individuals who provide assistance to the victims, such as delivering supplies or offering medical care.
- **Status**: A label that indicates the current state of a task or request, such as completed, in progress, or rejected.
- **Sufficient Information**: Consists of standard information such as contact information and information change according to the type of resource(s) that the responder wants to provide.
- **Task**: A specific action that needs to be performed by the responders to fulfill a user's request.
- **To-do list**: A list of tasks or actions that need to be completed, often used for tracking progress.
- **Translation feature**: A feature that automatically translates text from one language to another.
- **User**: A user that uses the system with different purposes designated by respective role.
- **Verification mechanism**: A process to authenticate and verify the identity and credentials of the (mainly) facilitator user role.
- **Verify**: The process of accepting or validating a user's request or action by a coordinator or facilitator or responder.
- **Victim**: A user role for individuals affected by a disaster (multiple disasters) that require assistance & support and possibly have some needs.


# Requirements

## 1. Functional Requirements

### 1.1 User Requirements

- 1.1.1 User Registration
    > - 1.1.1.1 User Account Creation: Users shall be able to create an account on the system. In emergency situations, account creation is not mandatory, and unregistered users are, by default, assigned the "victim" role for immediate access to essential features without mandatory account creation.
    > - 1.1.1.2 Registration Confirmation and Login: After successful registration, users shall receive a notification confirming the approval of their registration, indicating that the registration process is successful.
Users will be automatically redirected to the login page after registration.
    > - 1.1.1.3 Convenient Sign-In: At the login page, users have the option to save their login information for a convenient sign-in process in subsequent visits, eliminating the need to re-enter their credentials.
    > - 1.1.1.4 Role Selection: Upon logging in, users must choose their role to proceed. Initially, users will only see the "victim" role.
After submitting a successful role request, users will have access to view and select from their approved roles on the user role selection page after signing in.

- 1.1.2 User Roles
     > - Users shall have at least one of the roles below:

  - 1.1.2.1 Victim
     > - 1.1.2.1.1 Any user should be able to assume the role of a victim after providing the necessary information to the system.
     > - 1.1.2.1.2 Victims must have the capability to report their current situation and needs.
     > - 1.1.2.1.3 Victims should be able to access critical locations (Help centers, soup kitchens etc.)
     > - 1.1.2.1.4 Victim shall be able to get notifications and directions whenever any relevant asistance is available for him/her.

  - 1.1.2.2 Coordinator
     > - 1.1.2.2.1 Coordinators must be assigned by administrators.
    > - 1.1.2.2.2 Only administrators can unassign coordinators.
    > - 1.1.2.2.3 Coordinators should have the authority to suspend non-coordinator or non-administrator users.
    > - 1.1.2.2.4 Coordinators can request responders to take specific actions with providing all necessary details.
    > - 1.1.2.2.5 Coordinators shall be able to create tasks consisting of to-do action lists that can be marked as completed by responders, allowing for easy progress tracking of the tasks
    > - 1.1.2.2.6 Coordinators have the ability to remove assignees from tasks.
    > - 1.1.2.2.7 Coordinators shall receive notifications for new responders signing up for specific needs. 
    > - 1.1.2.2.8 Coordinators shall be able to view all user profiles, actions, and information provided by facilitators.
    > - 1.1.2.2.9 Coordinators shall be able to view, delete or reply to the requests.
    > - 1.1.2.2.10 Coordinators can share and update information they provide.
    > - 1.1.2.2.11 Coordinators shall be able to delete or update information shared by facilitators.
    > - 1.1.2.2.12 Coordinators shall be able to view, delete or reply to reported problems.
    > - 1.1.2.2.13 Coordinators shall be able to send requests to the admins.

  - 1.1.2.3 Facilitator
     > - 1.1.2.3.1 Responders and victims can apply for a facilitator role.
    > - 1.1.2.3.2 Facilitator role requires an additional verification process.
    > - 1.1.2.3.3 The facilitator role shall be granted through automatic authentication by the system, or through manual authentication by a coordinator or an admin.
    > - 1.1.2.3.4 Facilitators shall be able to create requests.
    > - 1.1.2.3.5 Facilitators shall be able to create resources.
    > - 1.1.2.3.6 Facilitators can view victims' needs and include them in their requests.
    > - 1.1.2.3.7 Facilitators can update requests with trackable changes.
    > - 1.1.2.3.8 Facilitator shall be able to provide feedback on any ongoing actions sent by the coordinators.
    > - 1.1.2.3.9 Facilitators should verify action requests from responders.
    > - 1.1.2.3.10 Facilitators shall be able to share and update information they provide.

  - 1.1.2.4 Responder
    > - 1.1.2.4.1 Responders must provide information (location, quantity, type, status, priority also preferably additional description) about the resources they can offer and add them to their profiles.
    > - 1.1.2.4.2 Any user wishing to become a responder must upload a valid identification document as a necessity for their role transition in the system.
    > - 1.1.2.4.3 Responders can accept or decline task assignments from coordinators.
    > - 1.1.2.4.4 Responders can comment on their actions using the sections on the windows provided for their actions.
    > - 1.1.2.4.5 Responders can update the status of their tasks as: to do, in progress, completed.
    > - 1.1.2.4.6 Responders shall be able to view all information provided by facilitators.
    > - 1.1.2.4.7 Responders can check off items in to-do lists provided by coordinators to track their actions.
    > - 1.1.2.4.8 Responders shall be able to see their current and previous tasks. 


  - 1.1.2.5 Admin
    > - 1.1.2.5.1 Admins shall be able to assign coordinator and facilitator roles to designated users.
    > - 1.1.2.5.2 Administrators can revoke user roles in cases of abuse or misuse.
    > - 1.1.2.5.3 Administrators can handle bug reports, respond to them, and apply fixes.
    > - 1.1.2.5.4 Administrators can provide technical assistance to coordinators.
    > - 1.1.2.5.5 Administrators can manually verify documents when needed.
    > - 1.1.2.5.6 Administrators can dynamically expand the system based on user needs and feedback.
    > - 1.1.2.5.7 Admin roles are exclusively granted by project owners.
    > - 1.1.2.5.8 Administrators can send notifications to other administrators.
    > - 1.1.2.5.9 Administrators have access to live system statistics.

- 1.1.3. Location Services
    > - Users shall be able to view the map and share their current location information on the map.
- 1.1.4. Information Filtering
    > - Users shall be able to search and filter the information provided by facilitators.
- 1.1.5. Disaster Reporting
    > - Users can report warnings about current disasters.

### 1.2 System Requirements

- Disaster Requirements

- 1.2.1 Multi-hazard support
   > - 1.2.1.1 The system shall provide multi-hazard support. The system shall support various types of disasters and emergencies, including natural disasters (e.g. earthquakes, floods, hurricanes), man-made disasters (e.g. explosions, fires, terrorist attacks), and public health emergencies (e.g. pandemics, epidemics). The system must be flexible enough to accommodate different needs and response strategies based on the disaster type.

- 1.2.2 Multilingual Support
    > - 1.2.2.1. The platform must support multiple languages to cater to a diverse user base.

- 1.2.3 Resource Management 

  - 1.2.3.1. Digital Resources
    > - 1.2.3.1.2. Resources must be digitized and quantified in the system.

  - 1.2.3.2. Categorization of resources
    > - 1.2.3.2.1. To facilitate distribution, sent resources should be categorized in detail, including the contents of each box, quantity, shoe/clothing size, etc. 

  - 1.2.3.3. Semantic relations between resources
     > - 1.2.3.3.1. Resources should have semantic relationships for efficient categorization.

  - 1.2.3.4. Dynamic needs
    > - 1.2.3.4.1. The platform should be flexible enough to adapt to the changing needs of disaster areas, depending on the location and stage of the disaster. This includes different needs in urban and rural areas, as well as different needs for surviving the disaster and educational needs.

- 1.2.4. Event Creation

  - 1.2.4.1. Creating New Events
    > - 1.2.4.1.1. The system shall allow users to create new events to notify other users of new supplies, requests for help, or other relevant information.
    > - 1.2.4.1.2. The system shall require users to provide details such as the event type (e.g., new supply arrival, urgent medical need), the event location, and any additional relevant information.
    > - 1.2.4.1.3 The system shall allow people to prioritize events.
    > - 1.2.4.1.4. The system shall ensure that all required fields are filled in before an event can be created.

  - 1.2.4.2. Target Audience
    > - 1.2.4.2.1. The system shall provide a feature for users to specify the target audience for the event (e.g., all users, users within a certain distance of the event location, and users with specific skills or resources).

  - 1.2.4.3. Duration and Visibility
    > - 1.2.4.3.1. The system shall allow users to specify a duration or expiration date for the event, after which it will no longer be visible to users.

  - 1.2.4.4. Event Filtering
    > - 1.2.4.4.1. The system shall allow users to filter events based on various criteria, such as event type, location, and target audience.
  
  - 1.2.4.5. Event Categorization
    > - 1.2.4.5.1. The system shall provide a feature to categorize the events based on different types of events such as supply notifications, medical needs, etc.
  
- 1.2.5. Actions

  - 1.2.5.1 Creating new actions
    > - 1.2.5.1.1. The system shall allow authorized users to create new actions in response to disaster events.
    > - 1.2.5.1.2. The system shall allow authorized users to provide action details such as the action type, the target group, and the due date.
    > - 1.2.5.1.3. The system shall ensure that all required fields are filled in before an action can be created.
    > - 1.2.5.1.4. The system shall provide a feature to categorize the actions based on different types of actions such as transportation, supply delivery, medical aid, etc.

  - 1.2.5.2. Task Assignment:
    > - 1.2.5.2.1. The system shall allow authorized users to assign specific tasks to other users.
    > - 1.2.5.2.2. The system shall allow authorized users to set deadlines for task completion.

  - 1.2.5.3. Prioritization
    > - 1.2.5.3.1. The system shall provide a feature to prioritize actions based on their urgency and impact on the affected population.

  - 1.2.5.4. Linking Actions to Events
    > - 1.2.5.4.1. The system shall allow authorized users to link the action to the corresponding event.
    > - 1.2.5.4.2. The system shall notify users who have expressed interest in the event.

  - 1.2.5.5 Actions Filtering 
    > - 1.2.5.5.1. The system shall allow users to filter actions based on various criteria, such as action type, location, and target audience.

- 1.2.6. Action Tracking

  - 1.2.6.1. Tracking action progress
    > - 1.2.6.1.1. The system shall allow authorized users to track the progress of each action and its associated tasks.
    > - 1.2.6.1.2. The system shall provide a feature to notify users when tasks are overdue or completed.
    > - 1.2.6.1.3. The system shall allow authorized users to update the status of each action and its associated tasks.
   
  - 1.2.6.2. Generating reports
    > - 1.2.6.2.1. The system shall provide a feature to generate reports on the overall progress of the disaster response efforts, including completed and pending actions, as well as their impact on the affected population.

- 1.2.7. Map-based operations
    > - 1.2.7.1. The platform should have a map-based interface that displays the warnings, where disasters occur most, actions, events taken during the disaster, 
    > - 1.2.7.2 The platform should have map can have various filtering options like location, category etc..
    > - 1.2.7.3 The platform should allow creating path on the map.


## 2. Non Functional Requirements

### 2.1 Security and Privacy

- 2.1.1. Data protection regulations
  > - 2.1.1.1 The platform shall prioritize and fully comply with applicable data protection regulations, including but not limited to the General Data Protection Regulation (GDPR) in Europe and the KVKK (Kişisel Verilerin Korunması Kanunu) in Turkey, to ensure the lawful and ethical handling of user data.

- 2.1.2. Personal information protection and confidentiality
  > - 2.1.2.1 The platform shall implement robust measures to safeguard the personal information and contact details of individuals affected by disasters, ensuring their privacy and confidentiality are maintained at all times. This includes encryption, access controls, and secure data storage practices.
