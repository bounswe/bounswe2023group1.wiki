<div align="center"><img src="https://user-images.githubusercontent.com/83069560/230832649-1788da25-6212-40a5-8eff-40955922ab59.png" alt="" width="150px" height="150px"><h1> ResQ </h1></div>
<h2>CMPE451 Group 1 - Milestone 1 Review</h2>

***

<details>
   <summary><h2>Project Overview and Project Status</h2></summary>
Our team is developing the "ResQ" disaster response platform with the primary aim of enhancing disaster response efforts. Our mission is to provide effective software tools and technology solutions for individuals who wish to help and those in need. Our objective is to create a software project that can assist affected communities during times of crisis.

Our immediate goal is to empower responders with the necessary tools and information to respond efficiently during disasters.

The software platform we are building places a strong emphasis on reliability and user-friendliness, designed to support responders in their critical tasks.

In this first milestone, our initial steps included organizing sub-teams and selecting the appropriate technology stack to optimize our development process. Sub-teams worked cohesively, holding regular meetings. As is customary in software development, we reviewed and refined our requirements, mockups, and UML diagrams. Later, our focus shifted to the initial setup of codebases, with particular attention given to the registration and login systems, as well as the authentication mechanism. We implemented different user roles as outlined in the project plan, currently implemented unregistered users (defaulted as victims), victims and partially implemented responder.

Significant progress has been made in enhancing the user-friendliness of our platform, particularly in terms of user speed and urgency when interacting with the application. Extensive discussions revolved around the registration system and the experience of unregistered users.

Our active collaboration with key stakeholders allowed us to gather valuable insights and feedback, which guided our development process. In response to customer requests and the nature of our application, we streamlined the authentication process, reducing the need for extensive information and complex mechanisms, resulting in a more user-friendly implementation.

Following our most recent customer meeting on October 31, 2023, we are fully committed to further refining and improving our application based on the feedback and notes we collected. We are eagerly anticipating our upcoming meeting to continue fine-tuning the platform.

This milestone represents a significant step towards the technical realization and improvement of our project. It involved making informed choices regarding tech stacks, establishing initial code setups, reviewing and updating requirements, enhancing registration and login systems, refining the authentication process, implementing victim and responder roles, and actively engaging with stakeholders. All of our decisions and updates are guided by the evolving project requirements.

</details>

***

<details>
   <summary><h2>A Summary of Planned Changes</h2></summary>
<ul>
<h3>Mobile</h3>
      <li><strong>Landing Page Transformation</strong>:
         <ul>
            <li>The current landing page will undergo significant modifications.</li>
            <li>It will be redesigned into a map page that supports guest view. This allows even non-logged-in users to gain a visual perspective.</li>
         </ul>
      </li>
      <li><strong>Sign-in & Sign-up Page Adjustments</strong>:
         <ul>
            <li>Wording and terminologies on both the sign-in and sign-up pages will be updated for clarity and improved user experience.</li>
         </ul>
      </li>
      <li><strong>User Profile Page Refinements</strong>:
         <ul>
            <li>The existing "User Profile" page will be renamed to "Account."</li>
            <li>The overall design, including details and action buttons, will be revamped to offer a more intuitive and user-friendly interface.</li>
         </ul>
      </li>
      <li><strong>Role Request Feature</strong>:
         <ul>
            <li>Users will now be able to request specific roles directly from the "Account" page. This change centralizes the role management process and provides a more streamlined experience.</li>
         </ul>
      </li>
      <li><strong>Request & Resource Creation Page Enhancements</strong>:
         <ul>
            <li>The fields present on both the Request and Resource creation pages will be finalized. We aim to make them more descriptive and easier for users to fill out, thereby ensuring accuracy in data input.</li>
         </ul>
      </li>
   </ul>


<h3>Frontend</h3>
<ul>
    <li><strong>Map Page</strong>
        <p>As per customer feedback and the requirements, the map page will have the following features added:</p> 
        <ul>
            <li> A list on the left that shows each item shown in the map. This list will be sortable by different parameters. </li>
            <li> Filtering for a variety of parameters will be added to the map as described in the requirements. </li>
            <li> A way to quickly add different objects (requests, resources, tasks) will be added. </li>
            <li> An annotations-based warning system will be added, as described in the requirements. </li>
        </ul>
    </li>
    <li><strong>Role Request</strong>
        <p>The role request page will be able to ask for different pieces of information based on what the user is applying for.</p> 
    </li>
    <li><strong>Improved Role Selection</strong>
        <p>Customer feedback showed us some confusion regarding what role selection is and what it does. We will aim to rectify that:</p> 
        <ul>
            <li>Descriptions for every role along with what they can accesss will be added to the role selection page.</li>
            <li>Setting a new role will redirect to that role's main page instead of the generic map.</li>
            <li>
                The role selection screen will only show roles that the user has access to. We will also present a version
                where other roles are greyed-out and there is a links to the application process. With these two versions,
                we will seek customer feedback.
            </li>
        </ul>
    </li>
    <li><strong>Sign In</strong>
        <p>More informative error messages will be added to the login page.</p>
    </li>

</ul>


</details>

***

<details>
   <summary><h2>A Summary of Customer Feedback and Reflections</h2></summary>

Our active collaboration with key stakeholders proved invaluable, providing us with essential insights and feedback that significantly influenced our development process. Responding to customer requests and considering the nature of our application, we made several noteworthy adjustments:

<h4>Authentication Streamlining:</h4> In response to customer feedback and to enhance user-friendliness, we streamlined the authentication process. We reduced the need for extensive information and complex mechanisms, making the application more user-friendly.

<h4>Multirole Feature:</h4> Customers expressed an interest in the multirole feature, where users can have multiple roles. However, we have decided to limit users to a single role at a time to maintain clarity and simplicity in our application.

<h4>Verification Processes:</h4> Customer inquiries about the verification process prompted us to make distinctions between roles. For victims, no verification is required, reducing user concerns. In contrast, we decided that responders will be asked to upload their ID for added security precautions. Other verification processes are still under consideration, and we plan to discuss them in detail during an upcoming customer meeting.

<h4>Privacy Policy and Terms:</h4> Customers inquired about our privacy policy and terms. While we have advised users to review these documents before registration, we acknowledge that the terms themselves have not yet been finalized within the group. We prioritize aligning these terms with our customers' expectations.

<h4>Direct Login via Phone Token:</h4> Customers expressed interest in an app feature that stores the phone's token for direct login. While this feature is not currently planned, our assumption is that users will register before a disaster occurs. This will enable an easy sign-in process during a crisis, utilizing pre-saved registration information. One customer appreciated the simplicity and ease of this approach.

Overall, our customer feedback has been instrumental in shaping our application and its features. We are committed to incorporating customer preferences and expectations into our ongoing development process to create a more user-centric and effective disaster response platform.

</details>

***



<details>
   <summary><h2>Deliverables</h2></summary/>


<h4>List of Deliverables</h4>

   *  3.1. Software Requirements Specification [Report v0.3](https://github.com/bounswe/bounswe2023group1/wiki/Requirements-Revision-for-Cmpe451-%E2%80%90v1-%E2%80%90%E2%80%90-Req-Version-0.3) | [Report v0.3.1](https://github.com/bounswe/bounswe2023group1/wiki/Requirements-Revision-for-Cmpe451-%E2%80%90v2-%E2%80%90%E2%80%90-Req-Version-0.3.1) | [Requirements latest v](https://github.com/bounswe/bounswe2023group1/wiki/Requirements)
   *  3.2. Software Design (UML diagrams)
   *  3.3. Scenarios and Mockups Web: [Web Scenario](https://github.com/bounswe/bounswe2023group1/wiki/User-Case-Scenario-For-Web) | [Web Refactored Mockups](https://www.figma.com/file/LmUQJGetWO7oD8qCHAwtbl/ResQ?type=design&node-id=542-696&mode=design&t=00ut9TFGLm9C5DV3-0)
   *  3.4. Scenarios and Mockups Mobile [Mobile Scenario](https://github.com/bounswe/bounswe2023group1/wiki/Milestone-1-Customer-Presentation-%7C-Mobile-Use-Case-Scenario) | [Mobile Refactored Mockups](https://www.figma.com/file/LmUQJGetWO7oD8qCHAwtbl/ResQ?type=design&node-id=597-4381&mode=design&t=BW7N3xzGo9uES6lV-0)
   *  3.5. Project Plan, Communication Plan, Responsibility Assignment Matrix [Project Plan](https://github.com/bounswe/bounswe2023group1/...) | [Communication Plan](https://github.com/bounswe/bounswe2023group1/wiki/Cmpe-451-Communication-Plan) | [RAM](https://docs.google.com/spreadsheets/d/1b1dIveiJImE1Wcf5tkhszOjz0kskqKGf8slYZ5rLzKE/edit#gid=0)
   *  3.6. Weekly reports and any additional meeting notes [Reports](https://github.com/bounswe/bounswe2023group1/tree/main/reports)
   *  3.7. [Milestone Review](https://github.com/bounswe/bounswe2023group1/wiki/Customer-Milestone-1-Report)
   *  3.8. Individual Contributions [Check below] 
   *  3.9. A pre-release version of our software [Software](https://github.com/bounswe/bounswe2023group1)

<h4>Status of Deliverables</h4>
<table>
  <thead align="center">
    <tr>
      <th>Deliverable</a></td>
      <th>Status</td>
      <th>Due Date</td>
    </tr>
  </thead>
  <tbody align="center">
    <tr>
      <td>Software Requirements Specification</td>
      <td>Delivered on time</td>
      <td>Friday, Nov 03 2023, 17:00 PM</td>
    </tr>
    <tr>
      <td>Software Design (UML diagrams)</td>
      <td>Delivered on time</td>
      <td>Friday, Nov 03 2023, 17:00 PM</td>
    </tr>
    <tr>
      <td>Scenarios and Mockups</td>
      <td>Delivered on time</td>
      <td>Friday, Nov 03 2023, 17:00 PM</td>
    </tr>
    <tr>
      <td>Project Plan, Communication Plan, Responsibility Assignment Matrix</td>
      <td>Delivered on time</td>
      <td>Friday, Nov 03 2023, 17:00 PM</td>
    </tr>
    <tr>
      <td>Weekly reports and any additional meeting notes</td>
      <td>Delivered on time</td>
      <td>Friday, Nov 03 2023, 17:00 PM</td>
    </tr>
    <tr>
      <td>Milestone Review</td>
      <td>Delivered on time</td>
      <td>Friday, Nov 03 2023, 17:00 PM</td>
    </tr>
    <tr>
      <td>Individual Contributions</td>
      <td>Delivered on time</td>
      <td>Friday, Nov 03 2023, 17:00 PM</td>
    </tr>
    <tr>
      <td>A pre-release version of software</td>
      <td>Delivered on time</td>
      <td>Friday, Nov 03 2023, 17:00 PM</td>
    </tr>
  </tbody>
</table>

<details>
   <summary><h4>Evaluation of Deliverables & Their Impact on Project Plan</h4></summary>

<h5>Software Requirements Specification: [Status: Completed and In Progress]</h5>
We have revised our requirements twice during this milestone in alignment with our project plan's scope. As we proceed through the project plan's life cycle, further adjustments will become necessary to ensure we continue to meet our evolving project goals. So, the status of Software Requirements Specification is completed for this milestone but in progress until the customer is happy.
<h5>Software Design (UML diagrams) and Mockups with Scenarios: [Status: Completed]</h5>
Our UML diagrams and mockups have been thoroughly revised and updated. We adopted a meticulous approach in this process, recognizing that these elements serve as the foundation for our project's development. Mockups, in particular, play a crucial role in guiding web and mobile development and facilitating communication across all project groups. Additionally, scenarios helped us to undertand what can customer request and also they were affective to showcase our project to the customers at our latest meeting.
<h5>Project Plan, Communication Plan, Responsibility Assignment Matrix: [Status: Completed and In Progress]</h5>
Communication Plan and RAM are updated and completed. The project plan is currently finalized, but it will undergo frequent updates to align with the evolving project processes. 
<h5>Weekly reports and any additional meeting notes: [Status: Completed]</h5>
We have prioritized the production of our reports, ensuring that each one is completed, accurate, and presented in a polished and professional format.
<h5>Milestone Review (this document): [Status: Completed]</h5>
We made a deliberate effort to present and document our work during the milestone review, aiming to establish a professional standard for our software project. This approach enhances our ability to communicate effectively with our customers, providing them with a comprehensive understanding of our progress and accomplishments.
<h5>Individual Contributions: [Status: Completed]</h5>
We adopted a similar process for individual contribution reports. These reports effectively showcase each team member's specific contributions and the value they have added to the project, providing a clear and transparent account of each member's role and impact.
<h5>Pre-release version of the software: [Status: Completed]</h5>
Our pre-release version of the software is now fully prepared and completed. We showcased it during our presentation and received positive feedback, indicating that it has been well-received and effectively developed.

<h2>Evaluation of Deliverables and Their Impact on the Project Plan</h2>
Reflect on the status of each deliverable and its effect on the project plan.
Discuss whether any adjustments to timelines, resource allocation, or objectives are necessary based on the deliverables' status.
</details>
</details>

*** 

<details>
<summary>
<h2>Tools and Processes</h2>
</summary>
<h4>Evaluation of Tools and Processes</h4>
In our project management, we leveraged various tools and processes to ensure effective coordination and progress tracking. Specifically, we utilized GitHub as our central platform for project management. Additionally, we maintained an up-to-date project plan and placed a strong emphasis on punctuality.

<h4>GitHub Usage:</h4>
GitHub played a pivotal role in our project management, facilitating task tracking and issue resolution. It was a reliable hub for documenting and resolving issues. Moreover, it served as a valuable communication channel, enabling seamless collaboration with other sub-teams. However, it's worth noting that there were some challenges related to parallel work with other teams, and certain discussions remained unresolved. We anticipate addressing these issues in the next milestone. To further streamline our task management, we plan to make full use of GitHub's project features. This will provide a faster and more comprehensive overview of task statuses, allowing us to track progress effectively, similar to our one-week sprints in labs.

<h4>Project Planning and Reporting:</h4>
Our commitment to project planning and regular reporting was integral to maintaining our project's momentum. During our weekly labs, we diligently reviewed the previous week's unfinished tasks, identifying reasons and addressing any issues that arose. Additionally, we remained proactive in resolving any problems faced by team members, whether by providing assistance or reassigning tasks to ensure adherence to our project plan. Our ability to estimate task durations and set achievable one-week sprints was a result of our ongoing experience and previous work. We consistently assessed our progress in these reports, which greatly informed our future planning.

<h4>Documentation:</h4>
Some team members took the initiative to document their work as well as the overall team's situation. These documents proved to be invaluable, as they helped identify pending tasks and inconsistencies within our project. The documentation from this milestone will continue to be beneficial in the upcoming phases of the project.

<h4>In conclusion,</h4> our project management during this milestone was effective in keeping us on track. We recognize that there were challenges, particularly in communication with other teams, but we are actively working to address these issues in the next milestone. Our commitment to project planning, reporting, and documentation has been instrumental in our progress, and we anticipate that these practices will continue to serve us well in the future.
</details>

***
<details>

<summary>
<h2>Requirements Adressed In This Milestone</h2>
</summary>

<h3> Report of Revisions </h3> 
<ul>
<li><a href="https://github.com/bounswe/bounswe2023group1/wiki/Requirements-Revision-for-Cmpe451-%E2%80%90v1-%E2%80%90%E2%80%90-Req-Version-0.3">Requirements v0.3</a></li>
</ul>
<ul>
<li><a href="https://github.com/bounswe/bounswe2023group1/wiki/Requirements-Revision-for-Cmpe451-%E2%80%90v2-%E2%80%90%E2%80%90-Req-Version-0.3.1">Requirements v0.3.1</a></li>
</ul>

<h3> Frontend </h3>
<ul>
<li>
1.1.1. User Registration was fully implemented.
</li>
<li>
1.2.7.1. The platform shall have a map interface was implemented generally. The work of adapting the page for 
different users will be adressed in ML2.
</li>
</ul>
<h3> Mobile </h3>
<ul>
<li>
1.1.1. User Registration was fully implemented.
</li>
<li>
1.1.2.1.1 A user logging in for the first time was assumed to be Victim and continued like that.
</li>
</ul>
<h3> Backend </h3>
<ul>
<li>
1.1.1. User Registration was fully implemented.
</li>
<li>
1.1.2.1.1 A user logging in for the first time was assumed to be Victim and continued like that.
</li>
<li>
1.1.2.1.2 Victim can report need with providing description about his/her situation.
</li>
<li>
1.1.2.2.2 Responder can create resources.


<li>
1.1.2.2.5. Responders shall be able to accept or decline task assignments from coordinators.
</li>



<li>
1.1.2.2.3. Coordinators shall be able to create tasks consisting of a list of actions.
</li>
<li>
1.1.2.2.3. Coordinators shall be able to specify details for actions, including name, type of action, location, recommended path from the previous action, and a comment in the form of free-form text.
</li>

</ul>
</details>


***

<details>
<summary>
<h2>Individual Contributions</h2>
</summary>

Kübra Aksu - [Indiviual Contribution Report](https://github.com/bounswe/bounswe2023group1/wiki/K%C3%BCbra-Aksu-Milestone-1-Report)

Çağrı Gülbeycan - [Individual Contribution Report](https://github.com/bounswe/bounswe2023group1/wiki/%C3%87a%C4%9Fr%C4%B1-G%C3%BClbeycan-CMPE-451-Milestone-1-Individual-Contribution-Report)  

Muhammet Ali Topcu - [Individual Contribution Report](https://github.com/bounswe/bounswe2023group1/wiki/Muhammet-Ali-Topcu's-Individual-Contribution-Report)  

Harun Reşid Ergen - [Individual Contribution Report](https://github.com/bounswe/bounswe2023group1/wiki/Harun-Re%C5%9Fid-Ergen-Milestone-1-Individual-Contribution-Report) 

Alperen Dağı - [Individual Contribution Report](https://github.com/bounswe/bounswe2023group1/wiki/Alperen-Da%C4%9F%C4%B1-CMPE-451-Milestone-1-Individual-Contribution-Report)

Volkan Öztürk - [Individual Contribution Report](https://github.com/bounswe/bounswe2023group1/wiki/Volkan-%C3%96zt%C3%BCrk-CMPE-451-Milestone-1-Individual-Contribution-Report)

Furkan Bülbül - [Individual Contribution Report](https://github.com/bounswe/bounswe2023group1/wiki/Furkan-Bülbül-CMPE-451-Milestone-1-Individual-Contribution-Report)

Ilgaz Er - [Individual Contribution Report](https://github.com/bounswe/bounswe2023group1/wiki/Ilgaz-Er-CMPE-451-Milestone-1-Individual-Contribution-Report)

</details>











