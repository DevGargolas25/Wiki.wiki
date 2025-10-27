We will show the analysis and implementation process of our application taking into account the feedback provided by the teacher. 

# 0. Project Resources

- **Project Management:** [GitHub Project Board](https://github.com/orgs/DevGargolas25/projects/2)  
- **Kotlin Repository:** [GitHub Repo](https://github.com/DevGargolas25/Kotlin)  
- **Flutter Repository:** [GitHub Repo](https://github.com/DevGargolas25/Flutter)  


# 1. Ethics Video
YouTube link: [▶️ Sprint 2 ethics video](https://youtu.be/UaP-uj6HjRI)



# 2. Business Questions (BQs)
In this section we will explain and highlight the business questions that were the basic guide in the construction of the application, but more importantly, in being closer to the user. 
## Flutter  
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

### BQ5: What are the most liked emergency videos?
#### Type 4
#### Tool: Videos Filter
#### Rationale : 
The app provides educational videos explaining evacuation methods, first aid, how to join the brigade, and campus safety topics. By knowing which videos are most searched, you can use that information to generate new content related to that topic or improve content that's important but infrequently viewed by users.
#### Implementation: 
* In our app, each video has tags that correspond to the type of content being viewed. Additionally, there's a filtering system to identify the most searched videos by users. 
* In the Firebase database, each video has an attribute called tags, which mentions the type of content to determine which ones are the most saved.

### BQ6: How quickly does the light sensor respond when the mobile phone changes environment frequently?
#### Type 1
#### Tool: Sensor Light
#### Rationale : 
This question allows us to determine how the application can adapt to different environments as quickly and optimally as possible. It also allows us to continue providing the user with automated tools that adapt to their current context. 
infrequently viewed by users.
#### Implementation:
In our application we have implemented a light sensor that when changing from different environment or solar radiation, it begins to send signals to increase or decrease the light of the screen. Each measurement will be saved to the Firebase database.

## Kotlin
### BQ1: How long does it take for the nearest brigadier to respond to an emergency alert after the user sends it?
#### Type 2
#### Tool: Firebase
#### Rationale : 
This question lets us know how efficient and fast the application is at calculating the closest route a dispatcher must take to reach a user. This is important because as an application, we want to give the user the results as quickly as possible to address the emergency.
#### Implementation: 
* In the database there is a document naming emergencies and there when the student needs a brigade member, when sending the alert the response time that it took a brigade member to attend to it is shown to obtain their application. 
* Also in the map view, thanks to the tools provided by the Google API, you can see the current student and brigade member's location. It's important to note that to access the location, users must request permission to accept it and the point can be generated on the map. 

### BQ2: What percentage of students have enabled location permissions for the app??
#### Type 3
#### Tool: Firebase
#### Rationale : 
This BQ helps us determine how efficiently the application responds to a request in an emergency situation, so we can address it as quickly as possible. This is done to minimize the number of delays that may occur.
#### Implementation: 
* We track through the main activity every time a user enables the location permission and send it to the Firebase Analytics engine. 

### BQ3: How many seconds does it take for the dynamic and predictive maps to generate an evacuation route in an emergency?
#### Type 2
#### Tool: API Google
#### Rationale : 
This BQ helps us with personal analytics since it allows us to identify, given two points (start and end), how efficient the app is in generating an optimal and appropriate route for the user.
#### Implementation: 
* On the map, when you have the user and brigade member's points, by pressing the "center on my location" button, it immediately generates the route so you know where to go to get to the emergency as quickly as possible.

### BQ4: How often do users update their medical history in the app per month? 
#### Type 2
#### Tool: Firebase
#### Rationale : 
This question directly impacts the users, it measures an action that an user make. It could generate a remainder for the user to keep the medical information updated.
#### Implementation: 
* We track every time a user updates their data and send it to the Firebase Analytics Engine.

### BQ5: What are the most common emergencies videos that users watch most? 
#### Type 4
#### Tool: Videos Filter
#### Rationale : 
The app provides educational videos explaining evacuation methods, first aid, how to join the brigade, and campus safety topics. By knowing which videos are most searched, you can use that information to generate new content related to that topic or improve content that's important but infrequently viewed by users.
#### Implementation: 
* In our app, each video has tags that correspond to the type of content being viewed. Additionally, there's a filtering system to identify the most searched videos by users. 
* In the Firebase database, each video has an attribute called tags, which mentions the type of content to determine which ones are the most saved.

### BQ6: In the last month, which emergency features have shown the highest and lowest adoption rates?
#### Type Mixed
#### Tool: Firebase
#### Rationale : 
This question helps to identify which features the users value the most and the lowest. It belongs to analysis because it informs decisions about improving or removing functionalities.
#### Implementation:
We track every time a user enters a certain feature/screen and send it to the analytics engine in Firebase.


# 3. Analytics Pipeline (AP)
  
[Pipeline.drawio](https://github.com/user-attachments/files/22691644/Pipeline.drawio)

<img width="1790" height="460" alt="Captura de pantalla 2025-10-27 103140" src="https://github.com/user-attachments/assets/22a00b37-f030-415c-84bc-af744787b401" />


### Pipeline Description 
1. Data Sources : Our transformation system begins with data from our light sensor, the database with initial data such as videos and user information when registering their data.
2. Integration and Ingestion Layer: In this layer we have two important parts, the Firebase API and the VMs. Remember that this is an architecture that implements the MVVM pattern, where when calling the API it takes the data from the data source and sends it to the VM so that it can begin processing it. 
3. Storage Layer: In the storage section, an adapter is implemented to help us transform different types of files from those understood or generated by our database. After this, the database has all the information stored, and the application begins to generate models or structured interfaces with the stored data and begin performing any operation. 
4. Processing layer: In this step, we have the Analytics VM that calls Firebase Analytics, which through the dashboard shows the different operations that the user performed and transforms each event into statistical graphs so that the analytics person can make decisions in the application.
5. Presentation layer: In this final layer, Firebase Analytics will be responsible for displaying the results of the user's  actions. To do this, we have Real-Time Analytics, which displays the screens visited, buttons pressed, the number of active users, and other features.


# 4. Architectural Design 
## General Architecture Style: **MVVM**

**Legend:** We represented the architecture in five parts for better understanding, and later each component will be explained thoroughly. Here we only explain the *architecture design*. Starting from the top: **UI, Views, VM, Model, DB.**

- We refer to **“views”** as files belonging to the *View*, which only manage the aesthetic parts of the application.  
- We refer to **“components”** as files that are **not views**, and are in charge of specific logic in the code, regardless of where they are in the architecture.  
- In the diagram, **patterns** are specified in the arrows with their names, so that it is easier to identify where exactly each pattern is.  

### **UI**
Contains the *Login* and *Create Account* views. These are part of the **View**, but we represent them independently because they connect externally with **Auth0** to securely authenticate users.  

### **Views**
Represent all views, including **NavShell**. This name is representative of the navigation center, since it manages that component. It is **central**, because all views connect to it, but we avoided drawing extra lines to prevent overloading the diagram.  

### **VM (ViewModel)**
This section of the architecture oversees the connection between all the views and the logic part of the app.  
Basically, the **Views** manage the *front*, while the rest manages the *back*, and through the **Orchestrator** we connect both.  

Specifically, in the VM, the data transferred from the **Orchestrator** is received and then sent to each of the specific components to manage it.  
For example, something related to user information is transferred to **User Logic**, which manages it.  

Each VM component is in charge of:
- Operations and calculations  
- Connections to external components (some, not all)  
- Database requests through the **Adapter**

The **Adapter** is the **only** component directly connected to the database. Therefore, all VM components connect to it.

### **Model**
When any VM component needs or requests anything regarding data—either reading or writing in the database—it communicates with the **Adapter**.  

The **Model** is where we have the main classes to manage data. For example, all data from users in the database would be received as *maps*, specifically *documents* (as Firebase declares them). The **Adapter** transforms these documents into *objects*, which the VM can use.  

All components in the Model are connected to the **Adapter**; again, we did not draw the lines for clarity.

### **DB (Database)**
This is where our data is finally stored—in our case, specifically **Firebase**. Notice that we have 2 **caches**: one for *users* and one for *analytics*.  
- The first is intended to store user data separately once the user has logged in. This data is crucial for our app’s development and needs to be accessed quickly.  
- The second works the same way but with *analytics data*. Since many calculations (averages, groupings, filtering, etc.) are performed, we want them to be done only once, reducing database queries without excessive memory usage.  

Both caches are **theoretical, not implemented yet**, but we included them in the architecture diagram because they are part of the design and will later be added.  

<img width="3259" height="1500" alt="Sprint2_architecture" src="https://github.com/user-attachments/assets/83ce85e8-c612-4ffa-b1d9-3b491f935c00" />

Diagram link: [Sprint 2 Architecture Design](https://lucid.app/lucidchart/a194e248-20c1-4aa2-8331-2a76e1fc35f6/edit?viewport_loc=-1320%2C-710%2C4253%2C2200%2C0_0&invitationId=inv_e7df5730-c46d-44c2-a3aa-5f7c7a883d5e)


---

## **Data Flow**

To highlight how the data would flow through the project, we made the following sequence diagrams:

### **Showing profile Information**
![See Profile SD](https://github.com/DevGargolas25/Wiki/blob/ae6d0360e9a3ab8c603e8f14d087087acb75b67d/Assets/Diagrama%20de%20secuencia.png)

### **Analytics Information**
![Imagen de WhatsApp 2025-10-04 a las 21 16 14_8a7d43d1](https://github.com/user-attachments/assets/3b3fb15c-3ba9-4d11-83fe-afdb77dbfff0)
( In our analytics pipeline we discussed how data visualization is finally done through FireBase Analytics Real Time. This diagrams shows the intended sequence for further development, when we include analytics version in the app, appart from the FireBase one)

## **Design Patterns**

### **Singleton**
- **Definition:** Ensures that a class has only one instance and provides a global point of access to it.  
- **Importance:** Prevents redundant instances and saves resources when a single shared object is needed.  
- **In our architecture:**  
  - **NavShell:** Acts as the central navigation handler, which naturally can only be one, since only one view is seen at the time. It is also important to notice its global access for any view.
  - **Orchestrator:** Coordinates interactions between Views and logic (specifically the VM). Having a single instance avoids synchronization issues, thus this is the entrance for data into the app; although not implemented, this would be furtherly crucial for security aspects. It also helps accomplish the facade pattern.  
  - **Adapter:** Serves as the unique gateway to the database; one instance avoids multiple uncontrolled DB connections, and helps code maintainability, because we know exactly who to ask for data, no other component can do it. 

### **Observer (NavShell)**
- **Definition:** Establishes a one-to-many dependency, where a change in one object automatically notifies and updates dependent objects.  
- **Importance:** Helps keep different parts of the UI consistent without tight coupling.  
- **In our architecture:** The **NavShell** observes external factors (e.g., sensors, user authentication status, navigation buttons in the navigation bar) and updates views accordingly.  

### **DAO (Data Access Object)**
- **Definition:** Provides an abstract interface to the database, isolating business logic from persistence logic.  
- **Importance:** Improves maintainability and testability by decoupling storage operations from application logic.  
- **In our architecture:** The **Adapter** is the only component that handles connection to the DB, thus, the only who can to direct queries to data, ensuring that VM logic does not directly deal with low-level database code.  

### **Facade**
- **Definition:** Provides a simplified interface to a complex subsystem.  
- **Importance:** Reduces dependencies between clients and subsystems, making the architecture easier to use and extend.  
- **In our architecture:** The **Facade** is evident in the mentione difference between front and back. The View doesn't know anything about the business logic, it only knows the orchestrator, asks him things and forgets. Instead of Views dealing with multiple API calls and complexities, they simply use the Facade, which abstracts away those details.  

### **Factory (User Logic)**
- **Definition:** Provides a way to create objects without specifying the exact class of the object that will be created.  
- **Importance:** Centralizes and standardizes object creation, making code easier to extend and maintain.  
- **In our architecture:** The **User Logic** creates different user-related objects, specifically students, brigadiers and analytics. By doing so, we can easily create new users with many similar characteristics (over 20 attributes) and still distinguish specific data and functionalities from each, while also ensuring flexibility in managing user data sources.  

### **Adapter**
- **Definition:** Allows incompatible interfaces to work together by translating one into another.  
- **Importance:** Improves reusability by making new or existing components interoperable without rewriting them.  
- **In our architecture:** The **Adapter** translates between the database (Firebase documents) and the app’s Model objects. This means the VM can always work with consistent objects, regardless of how the database structures its data. Furtherly, we would access the caches (user and analytics) thorugh the Adapter too, and, considering our app aims to become part of our university, which manages its data with a whole different architecture and services, it will help us into the future to easily interact with other required data from the university.

### **Repository (Adapter)**
- **Definition:** Mediates between the domain and data mapping layers using a collection-like interface for accessing data.  
- **Importance:** Separates business logic from data storage, making code easier to test and maintain.  
  It also makes it possible to change the data source without affecting the rest of the app.  
- **In our architecture:** The **Adapter** plays the role of Repository.  
  It is the only connection to the database and will also handle future caches.  
  By doing so, it increases the system’s flexibility and performance, especially once caching is fully implemented.


# 5. List of Implemented Features 
Below, we classify list **all the app functionalities** implemented, classifying them according to the six required feature types.  
Each one includes a short explanation of what the feature is and a justification for its type.

## 5.1 Kotlin Features

### **a. Functionality that uses at least one sensor in the phone**

**Feature:** *Color palette changes depending on ambient light* 
**Explanation:** The app uses the phone’s **light sensor** to detect brightness levels and automatically switch between light and dark modes in Compose (NavShell observes and applies the theme). 
**Justification:** Direct hardware-sensor usage that adapts the UI for readability and comfort.

**Feature:** *Maps API – Current Location Detection* 
**Explanation:** Uses the device **GPS** and Google Maps API to obtain real-time user location, enabling on-campus positioning, nearest safe-point lookup, and dispatcher routing. 
**Justification:** Relies on the location sensor to provide spatial context that powers navigation and emergency features.

---

### **b. Functionality that answers type 2 questions (direct user experience improvement)**

**Feature:** *Updating profile and medical information* 
**Explanation:** The user can update their profile and medical information. The changes made are reflected in all the services and are live, meaning that the assisting brigadier can see the updated information reliably. This feature is also tracked in the analytics pipeline, and shows how often users update their information, so with further analysis a feature where a notification pops up reminding them to update their information could be implemented.
**Justification:** Answers the "How often do the users update their information in a month?" question.

**Feature:** *One-tap SOS flow with confirmation* 
**Explanation:** A streamlined SOS action with a brief confirmation step reduces accidental taps and sends a well-formed alert (type, timestamp, location) to responders. 
**Justification:** Improves UX under stress by minimizing steps and ambiguity.

**Feature:** *“Center on my location” & quick route preview* 
**Explanation:** A persistent action in the map view recenters on the user. 
**Justification:** Immediate, visual feedback lowers cognitive load and speeds decision-making.

**Feature:** *“quick route preview* 
**Explanation:** Previews the fastest route to the assembly point or responder. 
**Justification:** Immediate, visual feedback lowers cognitive load and speeds decision-making.

**Feature:** *Emergency banner with live ETA* 
**Explanation:** After an alert, the UI shows a compact banner with **distance and ETA** to the assigned brigadist and updates as positions change. 
**Justification:** Answers “how long until help arrives?” directly in the interface.

---

### **c. Functionality that is context-aware**

**Feature:** *Role-aware NavShell (Analytics role)* 
**Explanation:** When an **analytics** user logs in, NavShell reveals an extra entry point to analytics screens and filters emergency data by building/zone. 
**Justification:** The UI adapts to user **role** and permissions, changing navigation and content automatically.

**Feature:** *Environment-aware theming* 
**Explanation:** The theme reacts to ambient light (sensor) and persists preference overrides when the user chooses a fixed theme. 
**Justification:** Context (environment + user choice) drives presentation for comfort and accessibility.

---

### **d. Functionality considered a smart feature**

**Feature:** *AI Emergency Assistant (GROQ LLM)* 
**Explanation:** An in-app assistant offers **real-time guidance** (fire, earthquake, medical) with short, actionable steps and follow-ups. 
**Justification:** Uses data and AI to personalize responses and reduce uncertainty during incidents.

**Feature:** *ETA & path quality estimation (Maps)* 
**Explanation:** Combines user and responder coordinates with **Directions API** results to estimate **ETA**, re-estimating as positions or routes change. 
**Justification:** Leverages live data to make the experience smarter and more reassuring.

**Feature:** *Video recommendations surface* 
**Explanation:** Uses basic interaction signals (likes/saves) to suggest training content on Home. 
**Justification:** Data-driven content ordering that improves relevance and engagement.

---

### **e. Functionality that allows user authentication**

**Feature:** *Auth0 authentication (login and account creation)* 
**Explanation:** OAuth 2.0/OIDC via **Auth0** with secure token handling and persisted sessions; integrates with Firebase for user data retrieval. 
**Justification:** Ensures secure access, identity, and session management across app flows.

---

### **f. Functionality that uses external services**

**Feature:** *Maps & Directions (Google Maps Platform)* 
**Explanation:** Uses external mapping, routing, and geocoding for live paths, distance, and ETA. 
**Justification:** Offloads complex navigation to a reliable external service for accuracy and performance.

**Feature:** *AI Assistant via GROQ API* 
**Explanation:** Connects to an external LLM endpoint to deliver concise, situation-aware guidance. 
**Justification:** External AI service enhances decision support beyond on-device logic.

---

### **Backend-Driven Features (Kotlin)**

Considering data lives in **Firebase**, these features communicate through the **Adapter/Repository** in the VM layer.

| **Feature** | **Description** | **Justification** |
|--------------|-----------------|-------------------|
| **Update profile** | Sends modified user data (medical notes, emergency contacts) to Firebase via Adapter. | Keeps identity and medical info current; essential for emergency screens. |
| **Fetch profile / medical data** | Loads user profile and key medical fields for Profile and Emergency views. | Personalizes UI and supports critical information display during incidents. |
| **Create & track SOS alerts** | Writes SOS records (type, time, coordinates) and updates status as responders engage. | Enables end-to-end emergency lifecycle and analytics. |
| **Fetch videos & interaction signals** | Retrieves training videos, tags, and basic engagement (likes/saves). | Powers Home recommendations and analytics of learning content. |
| **Responder location updates** | Reads responder positions for live map/ETA. | Enables reliable routing and reassurance to the user. |


---

## 5.2 Flutter Features


### **a. Functionality that uses at least one sensor in the phone**

**Feature 1:** *Color palette changes depending on ambient light*  
**Explanation:** The app uses the phone’s **light sensor** to detect brightness levels and automatically switch between light and dark modes.  
**Justification:** This directly uses the smartphone’s hardware sensor to adapt the UI, improving visibility and comfort depending on environmental lighting.

![L1](https://github.com/user-attachments/assets/0ad123f1-42de-4671-863a-6d73221eb49a) 

![L2](https://github.com/user-attachments/assets/3f793f48-5009-4007-8e78-34d00fefd61a)

<br>

**Feature 2:** Maps API – Current Location Detection
**Explanation:** Uses the GPS sensor in the phone to detect the user’s real-time location on campus (and actually anywhere). This allows the app to determine in which building or zone the user is during an emergency, while providing a guide for the user to locate himself in campus.
**Justification:** Relies directly on the location sensor to retrieve contextual spatial data, enabling subsequent emergency response and navigation features.

<img width="993" height="526" alt="Captura de pantalla 2025-10-04 204106" src="https://github.com/user-attachments/assets/fbd1c547-ee31-4069-a11b-0f67b6ed2744" />

---


### **b. Functionality that answers type 2 questions (direct user experience improvement)**

**Feature 1:** *Carousel of recommended videos*  
**Explanation:** Displays a dynamic carousel on the Home screen with recommended videos, allowing users to easily explore relevant content of the app, displaying how many likes each video has.  
**Justification:** It improves **usability and engagement**, making content discovery faster and visually attractive. 

<img width="952" height="569" alt="Captura de pantalla 2025-10-04 204311" src="https://github.com/user-attachments/assets/34918a2c-a9f0-4ffe-91fe-b002fb154021" />

<br>
<br>

**Feature 2:** *Button to go to the Brigade’s Instagram page*  
**Explanation:** Provides a shortcut from the home screen to the official Instagram of the Brigade, where people can find more information.  
**Justification:** It creates a more connected and interactive user experience by integrating social media presence directly into the app interface, making it **easy** for the user to find external information.

<img width="272" height="152" alt="image" src="https://github.com/user-attachments/assets/a39617e2-1081-4afe-88cd-e065adc6c34f" />

<img width="1004" height="900" alt="Captura de pantalla 2025-10-04 204404" src="https://github.com/user-attachments/assets/18619bc0-251c-483b-aa23-6ed24de9223c" />

<br>
<br>

**Feature 3:** *Display key medical information during an emergency*  
**Explanation:** Load key user data during an emergency and display it in a clear way; 
**Justification:** imagine someone having an asthma problem and cannot breath, even less talk. He needs to quickly show he has an asthma conditions, thus  he shows the medical information view in the emergency view; its different from profile information because there you can see all information, email, name, doctor name, etcétera, while here you see in big letters the person's condition.

![emergency](https://github.com/user-attachments/assets/b4b5a4a7-add6-4182-8fa7-85aecaacb6f5)

<br>

**Feature 4:** Maps API – Emergency Route Visualization
**Explanation:** It shows the user the campus' meeting points, calculates the closest one and the shortest route to it
**Justification:** Improves UX through intuitive visual feedback and dynamic navigation, reducing cognitive load during stressful situations. It can also be very useful for people who want to know the emergency route prior to entering any building in the campus.

<img width="557" height="534" alt="Captura de pantalla 2025-10-04 205035" src="https://github.com/user-attachments/assets/117907ee-129d-4e71-9849-e1ad82c8e12d" />

<img width="287" height="184" alt="image" src="https://github.com/user-attachments/assets/ae4fea17-b81b-41f3-b462-e886c8cc1a4c" />

<br>

**Feature 5:** Video filtering
**Explanation:** In the video section you can filter videos depending on their category
**Justification:** Improves UX by making browsing videos easier, helping the user find quicly what he/she desires.

<img width="620" height="600" alt="image" src="https://github.com/user-attachments/assets/c4f7f9bb-8fc3-4e51-a253-a57860c3f12e" />

<br>

**Feature 6:** Smart video searching
**Explanation:** In the video section you can search videos by topic, and it shows you those with words related in their title; for example, if you want to learn what are the campuse's emergency protocols, just search "procedure" and the app would help you find it.
**Justification:** Improves UX by making video searching easier, helping the user find he/she needs in a comfortable, clear and quick way. 

<img width="628" height="524" alt="image" src="https://github.com/user-attachments/assets/5b774f66-7404-4dc0-bcbc-02632a08acd5" />


---

### **c. Functionality that is context-aware**

**Feature:** Maps API – Campus Location Recognition
**Explanation:** Detects not only the user’s coordinates but also contextually identifies which building or area of the campus they are currently in.
**Justification:** The app adapts its displayed information (e.g., nearest exits, relevant safety routes) based on the user’s physical context, demonstrating awareness of their surroundings; this is evident when the analytics persona can filter emergencies by building. 

<img width="638" height="868" alt="image" src="https://github.com/user-attachments/assets/d4a7156a-4c69-49ef-b17e-0513f1d0ecdd" />
(picture taken when not in uni, thus the path is from my current location, another place in the city)


---

### **d. Functionality considered a smart feature**

**Feature:** *Analytics users’ dashboard adaptation*  
**Explanation:** The system shows the data for the analytics persona such that he can see data collected in an organized way.  
**Justification:** Clearly, displaying processed data to the analytics persona such that he can quickly and comfortably see it, is a feature that uses data to improve user experience. 

![Imagen de WhatsApp 2025-10-04 a las 20 24 15_2a8ccb04](https://github.com/user-attachments/assets/cf45b1e0-259e-4f01-99e4-58ab10e54b77)

<br>

**Feature:** *Maps API - Emergency map for brigadist shortest path*  
**Explanation:** The emergency view shows a map, where you can see the location of the brigadist assigned to help you, while also calculating the shortest path for him to arrive to you.
**Justification:** this feature uses data, in this case the location of the reported emergency and the brigadist's, to calculate a path for help to arrive, which is not just useful, but calms the person in need because he knows someone is comming and where he/she is. 

![Imagen de WhatsApp 2025-10-04 a las 21 04 37_74e5f1c5](https://github.com/user-attachments/assets/30f0a42d-7d42-49b9-b14a-ebcf58e38f91)

<br>

**Feature:** *Maps API - Emergency time calculation*  
**Explanation:** During an emergency the map shows the path the Brigadist's who's attending the emergency should follow, while it also calculates the time taken for him to arrive. This time is then displayed for the user to see, and it updates as the distance shortens.
**Justification:** This is a smart feature as it helps the person who reported the emergency know how much time is left for help to arrive, which is calculated taking into account the emergency's life location and the brigadist's. By using real time data, it updates the time. 

<img width="644" height="307" alt="image" src="https://github.com/user-attachments/assets/5d3dacf9-2437-42cf-ada3-c87fc0ee0dd0" />


---

### **e. Functionality that allows user authentication**

**Feature:** *Auth0 authentication (login and account creation)*  
**Explanation:** The app integrates **Auth0** for secure authentication, managing login, token verification, and session control.  
**Justification:** This feature ensures **secure access and identity verification**, protecting user data and controlling who can use the app. 

![Imagen de WhatsApp 2025-10-04 a las 20 36 03_406f8da9](https://github.com/user-attachments/assets/2924cffc-2578-4a25-9663-48de5e708a8b)


---

### **f. Functionality that uses external services**

**Feature 1:** *Emergency call button*  
**Explanation:** When the SOS button is pressed, the app automatically opens the phone’s **external calling app** to contact the medical center (its currently linked to one of our phone numbers to not disturb the actual medical center with developement trials).  
**Justification:** It relies on an **external phone service**, integrating the system’s call functionality to provide an immediate real-world response.

![Imagen de WhatsApp 2025-10-04 a las 21 09 44_5459e712](https://github.com/user-attachments/assets/11b46a10-afd1-44d8-9d51-52afe3932738)
(When button is selected an immediate call triggers) 

<br>

**Backend-Driven Features**
Considering our data is stored in an external service, Firebase, we list all functionalities that in different ways connect to it.

| **Feature** | **Description** | **Justification** |
|--------------|-----------------|----------------|
| **Update profile** | Sends modified user data to Firebase via the Adapter. | Keeps data synchronized and supports authentication workflows. It is key since any student who has any change in his/her medical record or needs must be easily and quickly updated |
| **Fetch profile data from backend** | Loads user profile data for the Profile view. | Enables personalized display, linked to both authentication and UX. |
| **Fetch videos from backend** | Retrieves video content both for the Home and Videos section. | Supports both the smart feature (recommendations) and user experience improvement. |

