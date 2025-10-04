## 0. Project Resources

- **Project Management:** [GitHub Project Board](https://github.com/orgs/DevGargolas25/projects/2)  
- **Kotlin Repository:** [GitHub Repo](https://github.com/DevGargolas25/Kotlin)  
- **Flutter Repository:** [GitHub Repo](https://github.com/DevGargolas25/Flutter)  

## 1. Ethics Video
Include the link or embed of the ethics video presentation created for this sprint.  

## 2. Business Questions (BQs)
In this section we will explain and highlight the business questions that were the basic guide in the construction of the application, but more importantly, in being closer to the user. 
### Flutter  
### BQ1: How long does it take for the nearest brigadier to respond to an emergency alert after the user sends it?
#### Type 2
#### Tool: Firebase
#### Rationale : 
This question lets us know how efficient and fast the application is at calculating the closest route a dispatcher must take to reach a user. This is important because as an application, we want to give the user the results as quickly as possible to address the emergency.
#### Implementation: 
* In the database there is a document naming emergencies and there when the student needs a brigade member, when sending the alert the response time that it took a brigade member to attend to it is shown to obtain their application. 
* Also in the map view, thanks to the tools provided by the Google API, you can see the current student and brigade member's location. It's important to note that to access the location, users must request permission to accept it and the point can be generated on the map. 

### BQ2: What is the average response time when sending an emergency alert?
#### Type 1
#### Tool: Firebase
#### Rationale : 
This BQ helps us determine how efficiently the application responds to a request in an emergency situation, so we can address it as quickly as possible. This is done to minimize the number of delays that may occur.
#### Implementation: 
* In the database we have an attribute called emerrequestTime which shows the time it will take to process the request and it is in the emergency document. 

### BQ3: How many seconds does it take for the dynamic and predictive maps to generate an evacuation route in an emergency?
#### Type 2
#### Tool: API Google
#### Rationale : 
This BQ helps us with personal analytics since it allows us to identify, given two points (start and end), how efficient the app is in generating an optimal and appropriate route for the user.
#### Implementation: 
* On the map, when you have the user and brigade member's points, by pressing the "center on my location" button, it immediately generates the route so you know where to go to get to the emergency as quickly as possible.

### BQ4: In the last month, which emergency features have shown the highest and lowest adoption rates? 
#### Type 3
#### Tool: SOS Options
#### Rationale : 
Knowing the types of emergencies most needed by users is essential for improving the logistics process and preparing brigade members. At the same time, it's important to know which services are least used in order to make decisions based on personal analytics.
#### Implementation: 
* In our implementation, when the SOS button is pressed, it displays the different types of emergencies that may occur, such as fire, earthquake, and medical assistance. From this information, we can determine which emergencies are the most common and which are not.

### BQ5: What are the most common emergencies videos that users watch most? 
#### Type 4
#### Tool: Videos Filter
#### Rationale : 
The app provides educational videos explaining evacuation methods, first aid, how to join the brigade, and campus safety topics. By knowing which videos are most searched, you can use that information to generate new content related to that topic or improve content that's important but infrequently viewed by users.
#### Implementation: 
* In our app, each video has tags that correspond to the type of content being viewed. Additionally, there's a filtering system to identify the most searched videos by users. 
* In the Firebase database, each video has an attribute called tags, which mentions the type of content to determine which ones are the most saved.

### BQ6: How quickly does the light sensor respond when the mobile phone changes environment frequently?
#### Type Mixted
#### Tool: Sensor Light
#### Rationale : 
This question allows us to determine how the application can adapt to different environments as quickly and optimally as possible. It also allows us to continue providing the user with automated tools that adapt to their current context.
infrequently viewed by users.
#### Implementation:
In our application we have implemented a light sensor that when changing from different environment or solar radiation, it begins to send signals to increase or decrease the light of the screen

## 3. Analytics Pipeline (AP)
  
[Pipeline.drawio](https://github.com/user-attachments/files/22691644/Pipeline.drawio)

### Pipeline Description 
1. Data Sources : Our transformation system begins with data from our light sensor, the database with initial data such as videos and user information when registering their data.
2. Integration and Ingestion Layer: In this layer we have two important parts, the Firebase API and the VMs. Remember that this is an architecture that implements the MVVM pattern, where when calling the API it takes the data from the data source and sends it to the VM so that it can begin processing it. 
3. Storage Layer: In the storage section, an adapter is implemented to help us transform different types of files from those understood or generated by our database. After this, the database has all the information stored, and the application begins to generate models or structured interfaces with the stored data and begin performing any operation. 
4. Processing layer: Once the data is clean and structured, the processing layer is responsible for performing operations on it. For example, we have functions like calculating a route, searching for a video, cleaning URLs, obtaining a student's location, and others found in the VMs. Then, it's passed to the orchestrator so that it, along with other methods, can send it to the view. 
5. Presentation Layer: Once the processing is complete, the presentation layer simply displays the final, desired result to the user. In our application, the views are responsible for interacting, receiving, and displaying the response to a user's action. Since we're talking about mobile applications, this one will be run in Android Studio to put it into production.


## 4. Architectural Design (AD)
Provide a complete architectural design including:
- Architecture diagrams
- Design patterns and tactics
- Rationale for each diagram and design choice  

## 5. List of Implemented Features 

### 5.1 Kotlin Features

- **Light Sensor for Adaptive Color Palette**  
  *Auto Theme:* Automatically switches between light and dark modes based on ambient light conditions, ensuring optimal readability and reduced eye strain while maintaining brand consistency.

- **GROQ API Implementation for Assistant**  
  *AI Emergency Assistant:* Integrates GROQ's LLM API to provide real-time emergency guidance and safety instructions for fires, earthquakes, and medical emergencies with secure API key management.

- **Google Maps API for Navigation**  
  *Location Services:* Provides real-time location tracking, emergency assembly point identification, distance calculations, ETA estimations, and evacuation route guidance with proper permission handling.

- **Emergency Reporting System**  
  *SOS Alert System:* Quick emergency reporting for Fire, Earthquake, and Medical incidents with multi-step confirmation, telemetry tracking, and automatic emergency personnel notification.

- **Auth0 Authentication Implementation**  
  *Secure Login:* OAuth 2.0/OpenID Connect authentication with social login options, secure token storage, session management, and Firebase integration for persistent authentication state.

---

### 5.2 Flutter Features

- **Light Sensor for Adaptive Color Palette**

  Automatically switches between light and dark modes based on ambient light conditions, ensuring optimal readability and reduced eye strain while        maintaining brand consistency.

- **OpenAI API Implementation for Assistant**

 Integrates OpenAI's LLM API to provide real-time emergency guidance and safety instructions for fires, earthquakes, and medical emergencies with secure API key management.

- **Google Maps API for Navigation**

Provides real-time location tracking, emergency assembly point identification, distance calculations, ETA estimations, and evacuation route guidance with proper permission handling. 

- **Emergency Reporting System**
 Quick emergency reporting for Fire, Earthquake, and Medical incidents with multi-step confirmation, telemetry tracking, and automatic emergency personnel notification. 

- **Auth0 Authentication Implementation**
 OAuth /OpenID Connect authentication with social login options, secure token storage, session management, and Firebase integration for persistent authentication state.

- **Videos  Implementation**
 Educational videos that explain topics such as first aid, evacuations, fires, and campus protocol.
