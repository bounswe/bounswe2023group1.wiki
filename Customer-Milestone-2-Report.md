<div align="center"><img src="https://user-images.githubusercontent.com/83069560/230832649-1788da25-6212-40a5-8eff-40955922ab59.png" alt="" width="150px" height="150px"><h1> ResQ </h1></div>
<h2>CMPE451 Group 1 - Milestone 1 Review</h2>

***

<details>
   <summary><h2>API endpoints</h2></summary>
   <blockquote>

   <details>
      <summary><h2>The API documentation.</h2></summary>
      <h3>1. Introduction</h3>
      <p>The ResQ - Disaster Response Platform Application API Documentation for Backend Services. In order to use the API endpoints, you first need to use /auth/signup endpoint, after registering to the application, you need to use /auth/signin endpoint to get JWT token to use in your requests. In addition, every endpoints are authorized for specific set of user roles, if you don't satisfy the requirement for the endpoint, you will receive 401 Unauthorized access error. There are five roles: Admin, Coordinator, Responder, Facilitator, and Victim </p>

---

   <h3>2. Authentication</h3>
   <ul>
   <li>
      <h4>/auth/signup</h4>
      <p>This endpoint is for users to signup to the application with providing relevant information. After signup, every user gains Victim role as default.  

Request body: {
  "name": "string",
  "surname": "string",
  "email": "string",
  "password": "string"
}.  

No need to send X-Selected-Role, since this endpoint is permitted for all users' usage.</p>
   </li>
   <li>
      <h4>/auth/signin</h4>
      <p>This endpoint is for users to signin to the application with their email and password. After signin, the service returns available roles for the user, their information, and JWT token.  

Request body: {
  "email": "string",
  "password": "string"
}

Response: {
  "jwt": "string",
  "id": 0,
  "name": "string",
  "surname": "string",
  "email": "string",
  "roles": [
    "string"
  ]
}
</p>
   </li>
   </ul>

<h5>After JWT token is received, the requests must be sent with headers:</h5>  
<ul>
<li>
<h5>Authorization: Bearer &lt;jwtToken&gt;</h5>  
</li>
<li>
<h5>X-Selected-Role: One of "Admin, Coordinator, Facilitator, Responder, Victim"</h5>  
</li>
</ul>

---

<h3>3. User Endpoint</h3>
<ul>
<li>
<h4>/user/requestRole</h4>
<p>This endpoint is designed for users to request a user role. If they provide eligible information, they are granted the role.</p>  

Request Params: 
<ul>
<li>
userId: "integer"
</li>
<li>
role: "string"
</li>
</ul>

</li>
<li>
<h4>/user/getUserInfo</h4>
<p>This endpoint is designed to get user information. Response body is below.</p> 

Request Params:  
<ul>
<li>
userId: "integer"
</li>
</ul>

Response:  
{
  "email": "string",
  "name": "string",
  "surname": "string",
  "roles": [
    "COORDINATOR"
  ]
}
 
</li>
</ul>

---

<h3>4. Task Endpoint</h3>
<ul>
<li>
<h4>/task/createTask</h4>
<p>This endpoint is designed for coordinators to create tasks. </p>  
Request Body:

{
  "assignerId": 0,
  "assigneeId": 0,
  "description": "string",
  "actions": [
    {
      "verifierId": 0,
      "description": "string",
      "startLatitude": 0,
      "startLongitude": 0,
      "endLatitude": 0,
      "endLongitude": 0
    }
  ],
  "resources": [
    {
      "senderId": 0,
      "categoryTreeId": "string",
      "gender": "MALE",
      "quantity": 0,
      "latitude": 0,
      "longitude": 0
    }
  ],
  "urgency": "LOW",
  "status": "TODO"
}

</li>
<li>
<h4>/task/acceptTask</h4>
<p>This endpoint is designed for responders to accept tasks. </p>  

Request Params:  
<ul>
<li>
taskId: "integer"
</li>
<li>
userId: "integer"
</li>
</ul>

</li>

<li>
<h4>/task/viewTasks</h4>
<p>This endpoint is designed for responders and coordinators to view tasks. </p>  

Request Params:  
<ul>
<li>
userId: "integer"
</li>
</ul>

Response:
[
  {
    "id": 0,
    "assignee": 0,
    "assigner": 0,
    "actions": [
      {
        "id": 0,
        "taskId": 0,
        "verifierId": 0,
        "description": "string",
        "startLatitude": 0,
        "startLongitude": 0,
        "endLatitude": 0,
        "endLongitude": 0,
        "dueDate": "2023-11-30T21:12:06.676Z",
        "createdDate": "2023-11-30T21:12:06.676Z",
        "completed": true
      }
    ],
    "description": "string",
    "resources": [
      {
        "id": 0,
        "senderId": 1,
        "quantity": 0,
        "gender": "MALE",
        "categoryId": "string",
        "latitude": 0,
        "longitude": 0
      }
    ],
    "feedbacks": [
      {
        "id": 0,
        "taskId": 0,
        "userId": 0,
        "message": "string"
      }
    ],
    "urgency": "LOW",
    "status": "TODO"
  }
]

</li>
</ul>

---

<h3>5. Resource Endpoint</h3>
<ul>
<li>
<h4>/resource/updateResource</h4>
<p>This endpoint is designed for responders to update resources they created. </p> 

Request Params:  
<ul>
<li>
resourceId: "integer"
</li>
</ul>

Request Body:
{
  "senderId": 0,
  "categoryTreeId": "string",
  "quantity": 0,
  "latitude": 0,
  "longitude": 0,
  "gender": "MALE"
}

</li>

<li>
<h4>/resource/deleteResource</h4>
<p>This endpoint is designed for responders and coordinators to delete resources. </p> 

Request Params:  
<ul>
<li>
resourceId: "integer"
</li>
</ul>

</li>

<li>
<h4>/resource/createResource</h4>
<p>This endpoint is designed for responders and coordinators to delete resources. </p> 

Request Body:
{
  "senderId": 0,
  "categoryTreeId": "string",
  "quantity": 0,
  "latitude": 0,
  "longitude": 0,
  "gender": "MALE"
}

</li>

<li>
<h4>/resource/viewResource</h4>
<p>This endpoint is designed for users to view resources. </p> 

Request Params:  
<ul>
<li>
resourceId: "integer"
</li>
</ul>

Response:
{
  "id": 0,
  "senderId": 0,
  "receiverId": 0,
  "categoryTreeId": "string",
  "gender": "MALE",
  "quantity": 0,
  "latitude": 0,
  "longitude": 0,
  "createdDate": "2023-11-30T21:57:47.651Z"
}

</li>

<li>
<h4>/resource/filterByDistance</h4>
<p>This endpoint is designed for users to view resources with filtering by location and distance. </p> 

Request Params:  
<ul>
<li>
longitude: "integer"
</li>
<li>
langitude: "integer"
</li>
<li>
distance: "integer"
</li>
</ul>

Response:
[
  {
    "id": 0,
    "senderId": 0,
    "receiverId": 0,
    "categoryTreeId": "string",
    "gender": "MALE",
    "quantity": 0,
    "latitude": 0,
    "longitude": 0,
    "createdDate": "2023-11-30T22:01:56.782Z"
  }
]

</li>
<li>
<h4>/resource/filterByCategory</h4>
<p>This endpoint is designed for users to view resources with filtering by category, location and/or userId. </p> 

Request Params:  
<ul>
<li>
categoryTreeId: "string"
</li>
<li>
longitude: "integer"
</li>
<li>
langitude: "integer"
</li>
<li>
userId: "integer"
</li>
</ul>

Response:
[
  {
    "id": 0,
    "senderId": 0,
    "receiverId": 0,
    "categoryTreeId": "string",
    "gender": "MALE",
    "quantity": 0,
    "latitude": 0,
    "longitude": 0,
    "createdDate": "2023-11-30T22:08:05.546Z"
  }
]

</li>
</ul>

---

<h3>6. Request Endpoint</h3>
<ul>
<li>
<h4>/request/updateRequest</h4>
<p>This endpoint is designed for facilitators to update requests they created. </p>

Request Params:  
<ul>
<li>
userId: "integer"
</li>
<li>
requestId: "integer"
</li>
</ul>

Request Body:
{
  "description": "string",
  "latitude": 0,
  "longitude": 0,
  "needs": [
    {
      "id": 0,
      "createdAt": "2023-11-30T22:08:23.539Z",
      "modifiedAt": "2023-11-30T22:08:23.539Z",
      "requester": "string",
      "categoryTreeId": "string",
      "description": "string",
      "quantity": 0,
      "latitude": 0,
      "longitude": 0,
      "request": "string",
      "status": "INVOLVED"
    }
  ],
  "status": "TODO",
  "urgency": "LOW"
}
</li>

<li>
<h4>/request/deleteRequest</h4>
<p>This endpoint is designed for facilitators to delete requests they created. </p>

Request Params:  
<ul>
<li>
userId: "integer"
</li>
<li>
requestId: "integer"
</li>
</ul>

</li>
<li>
<h4>/request/createRequest</h4>
<p>This endpoint is designed for facilitators to create requests. </p>

Request Params:  
<ul>
<li>
userId: "integer"
</li>
</ul>

Request Body:
{
  "description": "string",
  "latitude": 0,
  "longitude": 0,
  "needIds": [
    0
  ],
  "status": "TODO",
  "urgency": "LOW"
}

</li>
<li>
<h4>/request/viewRequestsByFilter</h4>
<p>This endpoint is designed for users to view requests by location, status, urgency and/or userId. </p>

Request Params:  
<ul>
<li>
longitude1: "integer"
</li>
<li>
latitude1: "integer"
</li>
<li>
longitude2: "integer"
</li>
<li>
latitude2: "integer"
</li>
<li>
status: "string"
</li>
<li>
urgency: "string"
</li>
<li>
userId: "integer"
</li>
</ul>

Response:
[
  {
    "id": 0,
    "requesterId": 0,
    "needIds": [
      0
    ],
    "urgency": "LOW",
    "status": "TODO",
    "latitude": 0,
    "longitude": 0,
    "description": "string",
    "createdDate": "2023-11-30T22:33:17.510Z"
  }
]

</li>
<li>
<h4>/request/viewAllRequests</h4>
<p>This endpoint is designed for users to view all requests. </p>

Response:
[
  {
    "id": 0,
    "requesterId": 0,
    "needIds": [
      0
    ],
    "urgency": "LOW",
    "status": "TODO",
    "latitude": 0,
    "longitude": 0,
    "description": "string",
    "createdDate": "2023-11-30T22:35:14.742Z"
  }
]

</li>
<li>
<h4>/request/filterByDistance</h4>
<p>This endpoint is designed for users to view all requests. </p>

Request Params:  
<ul>
<li>
longitude: "integer"
</li>
<li>
latitude: "integer"
</li>
<li>
distance: "integer"
</li>
</ul>

Response:
[
  {
    "id": 0,
    "requesterId": 0,
    "needIds": [
      0
    ],
    "urgency": "LOW",
    "status": "TODO",
    "latitude": 0,
    "longitude": 0,
    "description": "string",
    "createdDate": "2023-11-30T22:36:19.055Z"
  }
]

</li>
</ul>

---

<h3>7. User Profile Endpoint</h3>
<ul>
<li>
<h4>/profile/updateProfile</h4>
<p>This endpoint is designed for users to update their profile. </p>

Request Params:  
<ul>
<li>
userId: "integer"
</li>
</ul>

Request Body:
{
  "name": "string",
  "surname": "string",
  "birth_date": "2023-11-30",
  "gender": "MALE",
  "phoneNumber": "string",
  "bloodType": "string",
  "weight": 0,
  "height": 0,
  "state": "string",
  "country": "string",
  "emailConfirmed": true,
  "privacyPolicyAccepted": true,
  "city": "string"
}

</li>

<li>
<h4>/profile/getProfileInfo</h4>
<p>This endpoint is designed for users to view their profile. </p>

Request Params:  
<ul>
<li>
userId: "integer"
</li>
</ul>

Response:
{
  "name": "string",
  "surname": "string",
  "birth_date": "2023-11-30",
  "gender": "MALE",
  "phoneNumber": "string",
  "bloodType": "string",
  "weight": 0,
  "height": 0,
  "state": "string",
  "country": "string",
  "emailConfirmed": true,
  "privacyPolicyAccepted": true,
  "city": "string"
}
</li>
</ul>

---

<h3>8. Need Endpoint</h3>
<ul>
<li>
<h4>/need/updateNeed</h4>
<p>This endpoint is designed for victims and facilitators to update needs. </p>

Request Params:  
<ul>
<li>
userId: "integer"
</li>
<li>
needId: "integer"
</li>
</ul>

Request Body:
{
  "description": "string",
  "latitude": 0,
  "longitude": 0,
  "categoryTreeId": "string",
  "quantity": 0
}

</li>

<li>
<h4>/need/updateNeed</h4>
<p>This endpoint is designed for victims and facilitators to delete needs. </p>

Request Params:  
<ul>
<li>
userId: "integer"
</li>
<li>
needId: "integer"
</li>
</ul>

</li>

<li>
<h4>/need/createNeed</h4>
<p>This endpoint is designed for victims to create needs. </p>

Request Params:  
<ul>
<li>
userId: "integer"
</li>
</ul>

Request Body:
{
  "description": "string",
  "latitude": 0,
  "longitude": 0,
  "categoryTreeId": "string",
  "quantity": 0
}

</li>

<li>
<h4>/need/cancelNeed</h4>
<p>This endpoint is designed for victims and facilitators to cancel needs. </p>

Request Params:  
<ul>
<li>
needId: "integer"
</li>
</ul>

Request Body:
{
  "description": "string",
  "latitude": 0,
  "longitude": 0,
  "categoryTreeId": "string",
  "quantity": 0
}

</li>

<li>
<h4>/need/viewNeedsByUserId</h4>
<p>This endpoint is designed for victims and facilitators to view needs by userId. </p>

Request Params:  
<ul>
<li>
userId: "integer"
</li>
</ul>

Response:
[
  {
    "id": 0,
    "userId": 0,
    "categoryTreeId": "string",
    "description": "string",
    "quantity": 0,
    "latitude": 0,
    "longitude": 0,
    "requestId": 0,
    "status": "INVOLVED",
    "createdDate": "2023-11-30T22:54:14.210Z"
  }
]

</li>

<li>
<h4>/need/viewNeedsByFilter</h4>
<p>This endpoint is designed for victims and facilitators to view needs with filtering by location, categoryTreeId, and/or userId. </p>

Request Params:  
<ul>
<li>
longitude1: "integer"
</li>
<li>
latitude1: "integer"
</li>
<li>
longitude2: "integer"
</li>
<li>
latitude2: "integer"
</li>
<li>
categoryTreeId: "string"
</li>
<li>
userId: "integer"
</li>
</ul>

Response:
[
  {
    "id": 0,
    "userId": 0,
    "categoryTreeId": "string",
    "description": "string",
    "quantity": 0,
    "latitude": 0,
    "longitude": 0,
    "requestId": 0,
    "status": "INVOLVED",
    "createdDate": "2023-11-30T22:55:56.196Z"
  }
]

</li>

<li>
<h4>/need/viewNeed</h4>
<p>This endpoint is designed for victims and facilitators to view need by needId and userId. </p>

Request Params:  
<ul>
<li>
userId: "integer"
</li>
<li>
needId: "integer"
</li>
</ul>

Response:
{
  "id": 0,
  "userId": 0,
  "categoryTreeId": "string",
  "description": "string",
  "quantity": 0,
  "latitude": 0,
  "longitude": 0,
  "requestId": 0,
  "status": "INVOLVED",
  "createdDate": "2023-11-30T22:58:33.226Z"
}

</li>

<li>
<h4>/need/viewAllNeeds</h4>
<p>This endpoint is designed for victims and facilitators to view need all needs. </p>

Response:
[
  {
    "id": 0,
    "userId": 0,
    "categoryTreeId": "string",
    "description": "string",
    "quantity": 0,
    "latitude": 0,
    "longitude": 0,
    "requestId": 0,
    "status": "INVOLVED",
    "createdDate": "2023-11-30T23:00:21.821Z"
  }
]

</li>

<li>
<h4>/need/filterByDistance</h4>
<p>This endpoint is designed for victims and facilitators to view need by filtering distance. </p>

Request Params:  
<ul>
<li>
longitude: "integer"
</li>
<li>
latitude: "integer"
</li>
<li>
distance: "integer"
</li>
</ul>

Response:
[
  {
    "id": 0,
    "userId": 0,
    "categoryTreeId": "string",
    "description": "string",
    "quantity": 0,
    "latitude": 0,
    "longitude": 0,
    "requestId": 0,
    "status": "INVOLVED",
    "createdDate": "2023-11-30T23:00:57.950Z"
  }
]

</li>
</ul>

---

<h3>9. Action Endpoint</h3>
<ul>
<li>
<h4>/action/createAction</h4>
<p>This endpoint is designed for coordinators to create actions for the tasks they created. </p>

Request Body:
{
  "taskId": 0,
  "verifierId": 0,
  "description": "string",
  "startLatitude": 0,
  "startLongitude": 0,
  "endLatitude": 0,
  "endLongitude": 0,
  "dueDate": "2023-11-30T23:03:40.722Z",
  "completed": true
}

</li>

<li>
<h4>/action/viewActions</h4>
<p>This endpoint is designed for coordinators and responders to view actions for the tasks. </p>

Request Params:  
<ul>
<li>
taskId: "integer"
</li>
</ul>

Response:
[
  {
    "id": 0,
    "taskId": 0,
    "verifierId": 0,
    "description": "string",
    "startLatitude": 0,
    "startLongitude": 0,
    "endLatitude": 0,
    "endLongitude": 0,
    "dueDate": "2023-11-30T23:19:15.745Z",
    "createdDate": "2023-11-30T23:19:15.745Z",
    "completed": true
  }
]

</li>
</ul>

---

<h3>10. Notification Endpoint</h3>
<ul>
<li>
<h4>/notification/viewNotificationById</h4>
<p>This endpoint is designed for users to view their notifications by id. </p>

Request Params:  
<ul>
<li>
notificationId: "integer"
</li>
<li>
userId: "integer"
</li>
</ul>

Response:
{
  "id": 0,
  "createdAt": "2023-11-30T23:22:12.471Z",
  "modifiedAt": "2023-11-30T23:22:12.471Z",
  "userId": 1,
  "title": "string",
  "body": "string",
  "relatedEntityId": 0,
  "notificationType": "REQUEST",
  "read": true
}

</li>

<li>
<h4>/notification/viewAllNotifications</h4>
<p>This endpoint is designed for users to view all of their notifications by userId. </p>

Request Params:  
<ul>
<li>
userId: "integer"
</li>
</ul>

Response:
[
{
  "id": 0,
  "createdAt": "2023-11-30T23:22:12.471Z",
  "modifiedAt": "2023-11-30T23:22:12.471Z",
  "userId": 1,
  "title": "string",
  "body": "string",
  "relatedEntityId": 0,
  "notificationType": "REQUEST",
  "read": true
}
]

</li>
</ul>

---

<h3>11. Category Tree Node Endpoint</h3>
<ul>
<li>
<h4>/categorytreenode/getSubCategoryByName</h4>
<p>This endpoint is designed to provide users sub categories of a parent category. </p>

Request Params:  
<ul>
<li>
name: "string"
</li>
</ul>

Response:
[
  {
    "id": 0,
    "data": "string",
    "parent": "string",
    "children": [
      "string"
    ]
  }
]

</li>
<li>
<h4>/categorytreenode/getMainCategories</h4>
<p>This endpoint is designed to provide users main categories of the tree. </p>

Response:
[
  {
    "id": 0,
    "data": "string",
    "parent": "string",
    "children": [
      "string"
    ]
  }
]

</li>

<li>
<h4>/categorytreenode/getCategoryTree</h4>
<p>This endpoint is designed to provide return the whole category tree. </p>
</li>

</ul>

   </details>

   <details>
      <summary><h2>The link to the API.</h2></summary>

[Swagger API Documentation](https://api.resq.org.tr/resq/api/v1/swagger-ui/index.html)     
  
   </details>

   </blockquote>
</details>

<details>
   <summary><h2>Generated Unit Test Reports for Backend</h2></summary>

![backendtestreport](https://github.com/bounswe/bounswe2023group1/assets/42305974/49f1a0d3-9e4a-42e5-a0e2-460fdc3063d4)

</details>