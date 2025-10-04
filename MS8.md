# 0. Project Resources

- **Project Management:** [GitHub Project Board](https://github.com/orgs/DevGargolas25/projects/2)  
- **Kotlin Repository:** [GitHub Repo](https://github.com/DevGargolas25/Kotlin)  
- **Flutter Repository:** [GitHub Repo](https://github.com/DevGargolas25/Flutter)  


# 1. Ethics Video
Include the link or embed of the ethics video presentation created for this sprint.  


# 2. Business Questions (BQs)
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


# 3. Analytics Pipeline (AP)
  
[Pipeline.drawio](https://github.com/user-attachments/files/22691644/Pipeline.drawio)

### Pipeline Description 
1. Data Sources : Our transformation system begins with data from our light sensor, the database with initial data such as videos and user information when registering their data.
2. Integration and Ingestion Layer: In this layer we have two important parts, the Firebase API and the VMs. Remember that this is an architecture that implements the MVVM pattern, where when calling the API it takes the data from the data source and sends it to the VM so that it can begin processing it. 
3. Storage Layer: In the storage section, an adapter is implemented to help us transform different types of files from those understood or generated by our database. After this, the database has all the information stored, and the application begins to generate models or structured interfaces with the stored data and begin performing any operation. 
4. Processing layer: Once the data is clean and structured, the processing layer is responsible for performing operations on it. For example, we have functions like calculating a route, searching for a video, cleaning URLs, obtaining a student's location, and others found in the VMs. Then, it's passed to the orchestrator so that it, along with other methods, can send it to the view. 
5. Presentation Layer: Once the processing is complete, the presentation layer simply displays the final, desired result to the user. In our application, the views are responsible for interacting, receiving, and displaying the response to a user's action. Since we're talking about mobile applications, this one will be run in Android Studio to put it into production.


# 4. Architectural Design (AD)
## General Architecture: **MVVM**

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

---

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

## 5.2 Flutter Features


### **a. Functionality that uses at least one sensor in the phone**

**Feature:** *Color palette changes depending on ambient light*  
**Explanation:** The app uses the phone’s **light sensor** to detect brightness levels and automatically switch between light and dark modes.  
**Justification:** This directly uses the smartphone’s hardware sensor to adapt the UI, improving visibility and comfort depending on environmental lighting.

**Feature:** Maps API – Current Location Detection
**Explanation:** Uses the GPS sensor in the phone to detect the user’s real-time location on campus (and actually anywhere). This allows the app to determine in which building or zone the user is during an emergency, while providing a guide for the user to locate himself in campus.
**Justification:** Relies directly on the location sensor to retrieve contextual spatial data, enabling subsequent emergency response and navigation features.

---

### **b. Functionality that answers type 2 questions (direct user experience improvement)**

**Feature 1:** *Carousel of recommended videos*  
**Explanation:** Displays a dynamic carousel on the Home screen with recommended videos, allowing users to easily explore relevant content of the app, displaying how many likes each video has.  
**Justification:** It improves **usability and engagement**, making content discovery faster and visually attractive.

**Feature 2:** *Button to go to the Brigade’s Instagram page*  
**Explanation:** Provides a shortcut from the home screen to the official Instagram of the Brigade, where people can find more information.  
**Justification:** It creates a more connected and interactive user experience by integrating social media presence directly into the app interface, making it **easy** for the user to find external information.

**Feature 3:** *Display key medical information during an emergency*  
**Explanation:** Load key user data during an emergency and display it in a clear way; 
**Justification:** imagine someone having an asthma problem and cannot breath, even less talk. He needs to quickly show he has an asthma conditions, thus  he shows the medical information view in the emergency view; its different from profile information because there you can see all information, email, name, doctor name, etcétera, while here you see in big letters the person's condition.

**Feature:** OpenAI API – Real-time Emergency Guidance
**Explanation:** Integrates OpenAI’s LLM API to provide real-time safety and emergency guidance (fire, earthquake, medical, etc.) through natural-language responses.
**Justification:** Directly enhances user experience by reducing confusion and response time during emergencies, offering personalized, easy-to-follow instructions.

**Feature:** Maps API – Emergency Route Visualization
**Explanation:** It shows the user the campus' meeting points, calculates the closest one and the shortest route to it
**Justification:** Improves UX through intuitive visual feedback and dynamic navigation, reducing cognitive load during stressful situations. It can also be very useful for people who want to know the emergency route prior to entering any building in the campus.

---

### **c. Functionality that is context-aware**

**Feature:** *If the user belongs to Analytics, the view changes (adds a button to enter)*  
**Explanation:** When an “analytics” role user logs in, **NavShell** dynamically adapts the interface to include an extra analytics access button.  
**Justification:** The UI adapts based on the **user’s role (context)**, modifying navigation and displayed elements according to permissions.

**Feature:** Maps API – Campus Location Recognition
**Explanation:** Detects not only the user’s coordinates but also contextually identifies which building or area of the campus they are currently in.
**Justification:** The app adapts its displayed information (e.g., nearest exits, relevant safety routes) based on the user’s physical context, demonstrating awareness of their surroundings; this is evident when the analytics persona can filter emergencies by building. 

---

### **d. Functionality considered a smart feature**

**Feature:** *Analytics users’ dashboard adaptation*  
**Explanation:** The system shows the data for the analytics persona such that he can see data collected in an organized way.  
**Justification:** Clearly, displaying processed data to the analytics persona such that he can quickly and comfortably see it, is a feature that uses data to improve user experience. 

**Feature:** *Maps API - Emergency map for brigadist shortest path*  
**Explanation:** The emergency view shows a map, where you can see the location of the brigadist assigned to help you, while also calculating the shortest path for him to arrive to you.
**Justification:** this feature uses data, in this case the location of the reported emergency and the brigadist's, to calculate a path for help to arrive, which is not just useful, but calms the person in need because he knows someone is comming and where he/she is. 

**Feature:** *Maps API - Emergency time calculation*  
**Explanation:** d
**Justification:** d

---

### **e. Functionality that allows user authentication**

**Feature:** *Auth0 authentication (login and account creation)*  
**Explanation:** The app integrates **Auth0** for secure authentication, managing login, token verification, and session control.  
**Justification:** This feature ensures **secure access and identity verification**, protecting user data and controlling who can use the app.

---

### **f. Functionality that uses external services**

**Feature 1:** *Emergency call button*  
**Explanation:** When the SOS button is pressed, the app automatically opens the phone’s **external calling app** to contact the medical center (its currently linked to one of our phone numbers to not disturb the actual medical center with developement trials).  
**Justification:** It relies on an **external phone service**, integrating the system’s call functionality to provide an immediate real-world response.

**Backend-Driven Features**
Considering our data is stored in an external service, Firebase, we list all functionalities that in different ways connect to it.

| **Feature** | **Description** | **Justification** |
|--------------|-----------------|----------------|
| **Update profile** | Sends modified user data to Firebase via the Adapter. | Keeps data synchronized and supports authentication workflows. It is key since any student who has any change in his/her medical record or needs must be easily and quickly updated |
| **Fetch profile data from backend** | Loads user profile data for the Profile view. | Enables personalized display, linked to both authentication and UX. |
| **Fetch videos from backend** | Retrieves video content both for the Home and Videos section. | Supports both the smart feature (recommendations) and user experience improvement. |

---

## **Summary Table**

| **Feature** | **Category** | **Justification** |
|--------------|--------------|-------------------|
| Color palette change (NavShell) | Sensor-based | Uses phone’s light sensor to adjust UI theme |
| Recommended video carousel | UX improvement / Smart | Improves navigation and uses data to personalize results |
| Instagram button | UX improvement / External service | Improves engagement and connects to social media |
| Analytics role view change | Context-aware / Smart | UI adapts dynamically based on user role |
| Auth0 authentication | Authentication / External service | Manages secure login through external API |
| Emergency call button | External service | Uses external phone call system for real emergencies |
| Profile update to backend | Backend | Synchronizes user data updates with database |
| Fetch videos / profile / medical data | Backend | Retrieves dynamic data to support other features |


