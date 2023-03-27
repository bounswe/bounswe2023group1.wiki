# User Profiles
<table>
<thead>
<tr>
<th>
   <img src="https://user-images.githubusercontent.com/42305974/226458746-3cce6769-2e5c-4a9e-9333-2d74a6779a3d.jpg" width="500">
</th>
<th>
   <h2>Ahmet</h2>
   <p>Ahmet is a 34 years old businessman living in Istanbul, Turkey. He has a transportation company, located at Ümraniye, with many transportation vehicles such as trucks and buses. He is a benevolent person, that is why he registered to our Disaster Response Platform. After some time, an earthquake happened in Kahramanmaraş, Turkey. So, he is willing to help the disaster region immediately. </p>
</th>
</tr>
<tr>
<th>
   <img src="https://user-images.githubusercontent.com/42305974/226459733-33321dbd-1dda-4525-8a59-3f77b79ab9a1.jpg" width="500">
</th>
<th>
   <h2>Mehmet</h2>
   <p>Mehmet is a 30 years old truck driver living in Üsküdar, Istanbul. He is a helpful person. After an earthquake happened in Kahramanmaraş, he decided to take action and he discovered our Disaster Response Platform and signed up immediately and completed his profile. So, he is ready to help. </p>
</th>
</tr>
</thead>
</table>

# Preconditions

<ol>
<li>
Since Ahmet provides resources, he added necessary information to the system so that coordinators can be aware of him. He added information about himself and his company. The information he provides includes his real name and surname, place of residence, phone number, e-mail address,  name of his company, location of his company, the contact information of people responsible for communication during a disaster on behalf of his company, and detailed information of resources that company is ready to provide (in this case Transportation/Bus and Transportation/Truck) such as the number, capacity, license plate of his trucks and busses, So, he is already signed in to the platform and validated by the coordinators.
</li>
<li>
Mehmet completed his profile and he also selected what services he can provide (in this case, he can serve the disaster region as Transportation/Truck Driver.).
</li>
</ol>

# Scenario 
<ol>
<li> Ahmet sees a task assigned by the coordinators to provide 10 trucks. </li>
<li> Ahmet approves to do the task. </li>
<li> After 2 hours Mehmet completed his profile, he gets a notification that one of the coordinators wants to assign him a task. He sees that he must go to Ümraniye where Ahmet' s company is located and get one of his trucks. Then, he must drive to Kadıköy Anadolu High School where he gets boxes of aid collected by philanthropists. There is also the name and contact information of a responsible person. He must find that person when he arrives at the location. Then he must drive to Hatay Science School where earthquake victims stay. There is also contact information for a responsible person whom Mehmet must find after arriving in Hatay. Mehmet accepts the task. </li>
<li> After Mehmet's approval, one truck is reserved for him for some time. If he couldn't appear at the truck company's location before due time, his truck could be requested by some other helpful truck drivers. </li>
<li> After Mehmet went out from his house to go to Ümraniye, he changes the status of the action from "not started" to "in progress" </li>
<li> Mehmet appears at the company's location before due time and he is again validated as a truck driver there. </li>
<li> After a while, Mehmet goes to Kadıköy where the aid is prepared to be sent. All aids were categorized and collected (For example, trousers are collected according to their size.). </li>
<li> After truck is loaded, Mehmet ticks the box to inform coordinators that his truck is ready to go with 15 packages each containing a certain number of materials (For example 2 packages of trousers each are classified according to the gender and size.). </li>
<li> When one of the coordinators sees his action, this coordinator gives him necessary information about where he should drive, they offer him and after he accepts, he starts driving. </li>
<li> While driving, he may encounter some transportation difficulties (For example, a road may have become unusable due to the disaster.). To inform the coordinators he could report a problem. </li>
<li> After a while, Mehmet comes to the area where the aid is collected and distributed to the victims. He calls Berke who is the responsible person to meet Mehmet. </li>
<li> So, Mehmet completes his action and informs the platform about it. </li>
</ol>

# Addressed requirements
<ul>
<li> 1.1.1.4.1 Responder shall provide the necessary resources. The term “resources” refers to both labor(medical support, driving, etc.) and materials(food, clothing, tents, etc.).  Responders shall be able to add information about resources they can provide to their profiles to be used later. </li>
<li> 1.1.1.4.2 Everyone who wants to help shall be able to be a responder after providing sufficient information to the system. “Sufficient information” shall consist of standard information such as contact information and information change according to the type of resource(s) that the responder wants to provide. </li>
<li> 1.1.1.4.3 Responders shall be able to accept or decline an offer to accomplish a task assigned by the coordinator </li>
<li> 1.1.1.4.4 Responders shall be able to comment using the sections on the windows provided for their actions. </li>
<li> 1.1.1.4.5 Responders shall be able to update statuses of their tasks. The statuses are: not started, in progress, and completed. </li>
<li> 1.1.1.4.6 Responders shall be able to share their current location information on the map. </li>
<li> 1.1.1.4.10 Responders shall be able to report a problem during an action. </li>
<li> 1.1.1.4.11 Responders shall be able to tick boxes in a to-do list if a to-list is provided by coordinators for an action in order to track the series of actions.  </li>
<li> 1.1.1.4.12 Responders shall be able to see their current and previous tasks. If a responder rejects a task, the status of this task will be “rejected” automatically. </li>
<li> 1.1.1.2.4 Coordinators shall be able to request a responder to take a specific action. The coordinator must provide all the necessary information for the action.</li>
<li> 1.1.1.2.10 Coordinators shall be able to view, delete or reply to problems reported by responders. </li>
<li> 1.1.1.2.11 Coordinators shall be able to create to-do lists that are tickable by the responders in order to track the progress of the tasks. </li>
<li> 1.1.1.2.12 Coordinators shall be able to add due date information for the tasks they create. If a task is not accomplished by the due date, the coordinator can remove the assignee(s) from the task. </li>
</ul>

# Mockups
<img src="https://user-images.githubusercontent.com/42305974/227810061-73976df4-ca79-486b-8aba-6ee5b794dfa9.png" width="1000">
<img src="https://user-images.githubusercontent.com/42305974/227810181-f2db81bc-e883-470a-bf21-7208d6f5a11b.png" width="1000">
<img src="https://user-images.githubusercontent.com/42305974/227810064-6a305591-4f94-4962-b146-ac6111347a1b.png" width="1000">

<img src="https://user-images.githubusercontent.com/42305974/227810153-ac94059f-9a17-488a-8bd4-4c266356195c.png" width="1000">
<img src="https://user-images.githubusercontent.com/42305974/227810161-a81a499d-1a64-4c12-8006-6646b2af3f71.png" width="1000">
<img src="https://user-images.githubusercontent.com/42305974/227810158-b39c624e-1e72-4558-85a8-152c29acc5e3.png" width="1000">
<img src="https://user-images.githubusercontent.com/42305974/227810157-e20f48cc-3dd7-45ed-96a0-8cb307535c9b.png" width="1000">
<img src="https://user-images.githubusercontent.com/42305974/227810156-eb1408a1-2ac0-4245-9de9-69c054626ad9.png" width="1000">