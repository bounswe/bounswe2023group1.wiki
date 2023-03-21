
# Software Requirements Specification for Disaster Response Platform
**Version**: 0.1

**Date**: 2023/03/21

**Prepared by** : 

   [Group 1](https://github.com/bounswe/bounswe2023group1)
* [Alperen Dağı](Alperen-Dağı)
* [Cem Sarpkaya](Cem-Sarpkaya)
* [Çağrı Gülbeycan](Çağrı-Gülbeycan)
* [Furkan Bülbül](Furkan-Bülbül)
* [Harun Reşid Ergen](Harun-Reşid-Ergen)
* [Ilgaz Er](Ilgaz-Er)
* [Kübra Aksu](Kübra-Aksu)
* [Muhammet Ali Topcu](Muhammet-Ali-Topcu)
* [Sezer Çot](Sezer-Çot)
* [Volkan Öztürk](Volkan-Öztürk)

**Prepared for**:

Boğaziçi University - CMPE 352 Fundamentals of Software Engineering - Spring 2023

**Revision History**

| Name| Date | Reason for Change | Version
| -- | -- | -- | -- |
| 1 | 2023/03/21 | Adding initial version | 0.1 |

## 1. Functional Requirements
### 1.1 User Requirements
- 1.1.1 User Roles
  - 1.1.1.1 Victim
    > - 1.1.1.1.1 Victim shall be able to give information about the current situation (primarily his/her needs.)
    > - 1.1.1.1.2 Victim shall have an easy-to-use interface.
    > - 1.1.1.1.3 Victim shall be able to see important locations. (Help centers, soup kitchens etc.)
    > - 1.1.1.1.4 Victim shall be able to get notifications & directions whenever any kind of help is available for him/her.
    > - 1.1.1.1.5 The platform must be multilingual to provide use for multi-national people. 
    > - 1.1.1.1.6 The platform must have a translation feature that allows for semantic matching of needs.
    > - 1.1.1.1.7 The platform must display contact information for aid organizations.
    > - 1.1.1.1.8 The platform must allow users to filter aid organizations by proximity to their location.
    > - 1.1.1.1.9 The platform must allow people to enter requests and report needs for many who may not know how to use the platform. And must allow users to edit their entries and see the history of an entry.
    > - 1.1.1.1.10 The platform must allow people to prioritize urgent needs such as medications for chronic diseases.

  - 1.1.1.2 Coordinator
    > - 1.1.1.2.1 The coordinator role shall only be assigned by admins and other coordinators. However, the approval of at least one of the admins is required if a coordinator wants to assign the coordinator role to a user.
    > - 1.1.1.2.2 Coordinators shall be unassigned by admins only.
    > - 1.1.1.2.3 Coordinators shall be able to ban a user if this user is not a coordinator or admin.
    > - 1.1.1.2.4 Coordinators shall be able to request a responder to take a specific action. The coordinator must provide all the necessary information for the action.
    > - 1.1.1.2.5 Coordinators shall be able to publish, delete, or update calls for needs. These calls might or might not be eligible for being partially responded to.
    > - 1.1.1.2.6 Coordinators shall be able to view all user profiles, actions, calls, and information provided by facilitators.
    > - 1.1.1.2.7 Coordinators shall be able to view, delete or reply to the requests of the victims.
    > - 1.1.1.2.8 Coordinators shall be able to share information and update information shared by themselves.
    > - 1.1.1.2.9 Coordinators shall be able to delete, update, or (verify?) information shared by facilitators.
    > - 1.1.1.2.10 Coordinators shall be able to view, delete or reply to problems reported by responders.
    > - 1.1.1.2.11 Coordinators shall be able to create to-do lists that are tickable by the responders in order to track the progress of the tasks.
    > - 1.1.1.2.12 Coordinators shall be able to add due date information for the tasks they create. If a task is not accomplished by the due date, the coordinator can remove the assignee(s) from the task.

  - 1.1.1.3 Facilitator
    > - 1.1.1.3.1 Anyone can apply for a facilitator role.
    > - 1.1.1.3.2 Facilitator role shall require an additional verification mechanism.
    > - 1.1.1.3.3 Facilitator role shall be given by: system by automatic authentication OR coordinator by manual authentication OR admins by manual authentication.
    > - 1.1.1.3.4 Facilitators shall enter information that encompasses the needs of a single person but also a community.
    > - 1.1.1.3.5 Facilitator should approve & verify the Victim’s requests that are larger than the needs of X many people, to prevent abuse.
    > - 1.1.1.3.6 Facilitator shall easily update information that is related to the current situation & needs of people. The information should be trackable.
    > - 1.1.1.3.7 Facilitator shall give feedback about any ongoing actions that are sent by the coordinators.
    > - 1.1.1.3.8 Facilitator shall not change any ongoing actions that are sent by the coordinators.
    > - 1.1.1.3.9 Facilitator shall not assign any actions to the Responders.
    > - 1.1.1.3.9 Facilitator should give suggested actions to the Coordinators.
    > - 1.1.1.3.10 Facilitator should verify low-scale action requests that are sent by Responders.

  - 1.1.1.4 Responder
    > - 1.1.1.4.1 Responder shall provide the necessary resources. The term “resources” refers to both labor(medical support, driving, etc.) and materials(food, clothing, tents, etc.).  Responders shall be able to add information about their skills, expertise, or facilities to their profiles to be used later in need for verification. Some information must be provided for specific tasks. Driver license for a driving task can be given as an example for such a case.
    > - 1.1.1.4.2 Everyone who wants to help shall be able to be a responder after providing sufficient information to the system. “Sufficient information” shall consist of standard information such as contact information and information change according to the type of resource(s) that the responder wants to provide. 
    > - 1.1.1.4.3 Responders shall be able to accept or decline an offer to accomplish a task assigned by the coordinator
    > - 1.1.1.4.4 Responders shall be able to comment using the sections on the windows provided for their actions.
    > - 1.1.1.4.5 Responders shall be able to update the statuses of their tasks. The statuses are: not started, in progress, and completed.
    > - 1.1.1.4.6 Responders shall be able to share their current location information on the map.
    > - 1.1.1.4.7 Responders shall be able to accomplish their tasks using 3rd party applications unless otherwise stated by the coordinator of the task as long as they provide the necessary information such as order number, tracking number, etc.
    > - 1.1.1.4.8 Responders shall be able to claim for completing the tasks posted by the coordinators in the "calls for help" section to meet the needs of the victims.
    > - 1.1.1.4.9 Responders shall be able to provide all or some of the needs of victims if the "eligible for partial providing" option is selected by the coordinator of the announcement on the "calls for help section".
    > - 1.1.1.4.10 Responders shall be able to view all information provided by facilitators.
    > - 1.1.1.4.11 Responders shall be able to search and filter among the information provided by facilitators.
    > - 1.1.1.4.12 Responders shall be able to report a problem during an action.
    > - 1.1.1.4.13 Responders shall be able to tick boxes in a to-do list if a to-list is provided by coordinators for action in order to track the series of actions.  

### 1.2 System Requirements

- 1.2.1 Multi-hazard support

  - 1.2.1.1 Communication and coordination
    > - 1.2.1.1.1  It is important to establish a centralized command center where all response teams can communicate and share information. This center should have the necessary technology and infrastructure to support communication, including radios, satellite phones, and internet connectivity.
    > - 1.2.1.1.2  Protocols should be established for sharing information and coordinating efforts. This includes establishing standard operating procedures for communication, assigning clear roles and responsibilities to each response team, and establishing protocols for requesting and allocating resources.
  - 1.2.1.2 Deployment of specialized equipment and resources to address specific hazards that may be present
    > - 1.2.1.2.1 Equipment and resources should be deployed based on the specific hazards that are present and the needs of the affected communities. Response teams must be adequately trained and equipped to manage each hazard effectively, as well as to work collaboratively with other response teams to ensure efficient use of resources.
    > - 1.2.1.2.2 it is important to prioritize the safety of response teams and the affected community. Proper personal protective equipment (PPE) should be provided, and response teams must follow established protocols for managing hazardous materials and ensuring safe working conditions.
  - 1.2.1.3 Development and implementation of strategies that can address multiple hazards simultaneously
    > - 1.2.1.3.1 Integrating public health messaging into disaster communications. By incorporating public health messaging into disaster communications, response teams can address the health risks associated with multiple hazards simultaneously.
  - 1.2.1.4 Development of long-term strategies to mitigate the impact of future disasters
    > - 1.2.1.4.1 Implementing building codes and standards to withstand natural disasters, developing early warning systems and disaster response plans, investing in infrastructure that is designed to be more resilient to disasters, and developing programs to educate communities on disaster preparedness and response.
    > - 1.2.1.4.2 It is important to engage a wide range of stakeholders, including community leaders, government officials, disaster management agencies, and other organizations involved in disaster response efforts. Collaboration is key to developing effective long-term strategies that address the unique needs and challenges of each community.
    > - 1.2.1.4.3 Long-term strategies must be informed by a comprehensive understanding of the risks and vulnerabilities of the community. This requires ongoing risk assessments and monitoring, as well as the development of systems to collect and analyze data on disasters and their impacts.

- 1.2.3 Resource Management 
  - 1.2.3.1. Digitalized resources
    > - 1.2.3.1.2. Resources should be quantized and digitalized on the system.
  - 1.2.3.2. Categorization of resources
    > - 1.2.3.2.2. To facilitate distribution, sent resources should be categorized in detail, including the contents of each box, quantity, shoe/clothing size, etc. 
  - 1.2.3.3. Semantic relations between resources
     > - 1.2.3.3.1. Resources should have semantic relations. For example, boots and shoes or heaters and blankets should have the same categories as they meet similar needs.
  - 1.2.3.4. Dynamic needs
    > - 1.2.3.4.1. The platform should be flexible enough to adapt to the changing needs of disaster areas, depending on the location and stage of the disaster. This includes different needs in urban and rural areas, as well as different needs for surviving the disaster and educational needs.
  - 1.2.3.5. Map-based operations
    > - 1.2.3.5.1. The platform should have a map-based interface that displays the actions taken during the disaster, including a heat map. The map should be more semantic than similar projects like "Afetharita.
- 1.2.4. Event Creation
  - 1.2.4.1. Creating New Events
    > - 1.2.4.1.1. The system shall allow users to create new events to notify other users of new supplies, requests for help, or other relevant information.
    > - 1.2.4.1.2. The system shall require users to provide details such as the event type (e.g., new supply arrival, urgent medical need), the event location, and any additional relevant information.
    > - 1.2.4.1.3. The system shall ensure that all required fields are filled in before an event can be created.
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
    > - 1.2.5.1.2. The system shall allow authorized users to provide action details such as the action type, the target group, and the time frame.
    > - 1.2.5.1.3. The system shall ensure that all required fields are filled in before an action can be created.
    > - 1.2.5.1.4. The system shall provide a feature to categorize the actions based on different types of actions such as transportation, supply delivery, medical aid, etc.
  - 1.2.5.2. Assigning tasks
    > - 1.2.5.2.1. The system shall allow authorized users to assign specific tasks to other users or teams.
    > - 1.2.5.2.2. The system shall allow authorized users to set deadlines for task completion.
  - 1.2.5.3. Prioritization
    > - 1.2.5.3.1. The system shall provide a feature to prioritize actions based on their urgency and impact on the affected population.
  - 1.2.5.4. Linking Actions to Events
    > - 1.2.5.4.1. The system shall allow authorized users to link the action to the corresponding event.
    > - 1.2.5.4.2. The system shall notify users who have expressed interest in the event.

- 1.2.6. Action Tracking
  - 1.2.6.1. Tracking action progress
    > - 1.2.6.1.1. The system shall allow authorized users to track the progress of each action and its associated tasks.
    > - 1.2.6.1.2. The system shall provide a feature to notify users when tasks are overdue or completed.
    > - 1.2.6.1.3. The system shall allow authorized users to update the status of each action and its associated tasks.
    > - 1.2.6.1.4. The system shall allow users to filter actions based on various criteria, such as action type, location, and target audience.
  - 1.2.6.2. Generating reports
    > - 1.2.6.2.1. The system shall provide a feature to generate reports on the overall progress of the disaster response efforts, including completed and pending actions, as well as their impact on the affected population.




## 2. Non Functional Requirements
### 2.1 Security and Privacy
- 2.1.1. Data protection regulations
  > 2.1.1.1 The platform should prioritize and comply with data protection regulations such as GDPR/KVKK
- 2.1.2. Personal information protection and confidentiality
  > 2.1.2.1 Personal information and contact details of individuals affected by the disaster should be protected and kept confidential.
