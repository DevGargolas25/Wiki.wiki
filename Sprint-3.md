# 0. Project Resources

- **Project Management:** [GitHub Project Board](https://github.com/orgs/DevGargolas25/projects/2)  
- **Kotlin Repository:** [GitHub Repo](https://github.com/DevGargolas25/Kotlin)  
- **Flutter Repository:** [GitHub Repo](https://github.com/DevGargolas25/Flutter)  


# 1. Ethics Video
YouTube link: [▶️ Sprint 3 ethics video](https://youtu.be/kneqBNWFFis)


# 2. Business Questions (BQs)
In this section we will explain and highlight the business questions developed during this spring for the application.

## Flutter  
### BQ1: What are the most common emergencies presented in campus? 
#### Type 4
#### Tool: Firebase and Analytics dashboard
#### Rationale:  Insurance companies would be interested in the most common emergencies that occur in the university so they can offer a specific insurance for the students and for the university.
#### Implementation: When a user reports an emergency, the app writes an Emergency object to Firebase with a type (medical, earthquake, or fire) and location metadata. The analytics dashboard aggregates these records to render: (1) a pie chart showing the proportion of incidents by type, and (2) a heat map visualizing incident frequency across locations.

### BQ2: Which are the most common medical issues and allergies type among students and faculty?
#### Type 4
#### Tool: Firebase and Analytics dashboard
#### Rationale : This question helps us identify students who are requesting or experiencing an emergency, what medical history or allergies they have, so we know how to act and what material or information we can add to the application to make it as user-friendly as possible.
#### Implementation: d

### BQ3: What is the distribution of blood type among students and faculty?
#### Type 4
#### Tool: Firebase and Analytics dashboard
#### Rationale: Emergencies are always very unexpected, and blood is of critical need during them. By understanding the distribution of people by their blood type our client can prepare and respond more appropiatelly to emergencies
#### Implementation: When people register into the application we ask them for their blood type. Thus, in our data base we already have the data, we just implement an adecuate query through our analytics dashboard to filter only the blood type and make the corresponding addition. The final result is a bar graph to show the blootype distribution of our users. 


## Kotlin
### BQ1: How likely is a student to use the AI assistant during and emergency?
#### Type 3
#### Tool: Firebase and analytics dashboard
#### Rationale: This question will help us understand how effective and useful the AI assistant can be during emergencies, as some users may prefer to just talk to a human or wait for the help, so answering this question can help us see if the feature actually provides value during those critical moments.
#### Implementation: Everytime an emergency is sent, it has the attribute of "ChatUsed", which is a boolean. If the user interacts with the chat during and emergency it changes to true, and if they don't it stays in false. The analytics pipeline then queries all the emergencies and shows the result in a pie chart, comparing the two possible scenarios.

### BQ2: What is the satisfaction rate for the AI assistant?
#### Type 3
#### Tool: Firebase and Analytics Dashboard
#### Rationale: This question will help us understand the general effectiveness of the AI assistant and will help us improve its performance overtime with constant feedback.
#### Implementation: Like and dislike button for every AI answer. The likes and dislikes are stored in firebase and then shown in the dashboard as a pie chart comparing the two.

### BQ3: How many alerts have been sent each month in the current year?
#### Type 1 
#### Tool: Firebase + BigQuery
#### Rationale: This question helps us identify how active the users are when sending emergency alerts and analyze the usage behavior throughout the year. It also allows us to detect if there are specific months where emergencies occur more frequently, helping us understand user engagement and app performance over time.
#### Implementation: Each time a user sends an emergency alert, an event called alert_sent is logged in Firebase Analytics. This event includes information such as the alert type, the exact time it was sent, the current month and year, and the user’s device and OS version. Through the automatic integration between Firebase Analytics and BigQuery, these events are exported and stored in the table alert_sent_simulated_monthly, where the total number of alerts per month is calculated. This data is later visualized in the dashboard through a bar chart, showing how many alerts have been sent each month in the current year.


# 3. List of features implemented previously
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

**Feature 1:** *Color palette changes depending on ambient light*  
**Explanation:** The app uses the phone’s **light sensor** to detect brightness levels and automatically switch between light and dark modes.  
**Justification:** This directly uses the smartphone’s hardware sensor to adapt the UI, improving visibility and comfort depending on environmental lighting.

<img width="300" height="600" alt="Captura de pantalla 2025-10-04 205035" src="https://github.com/user-attachments/assets/0ad123f1-42de-4671-863a-6d73221eb49a" />

<img width="300" height="600" alt="Captura de pantalla 2025-10-04 205035" src="https://github.com/user-attachments/assets/3f793f48-5009-4007-8e78-34d00fefd61a" />

---

**Feature 2:** Maps API – Emergency Route Visualization
**Explanation:** It shows the user the campus' meeting points, calculates the closest one and the shortest route to it
**Justification:** Improves UX through intuitive visual feedback and dynamic navigation, reducing cognitive load during stressful situations. It can also be very useful for people who want to know the emergency route prior to entering any building in the campus.

<img width="450" height="300" alt="Captura de pantalla 2025-10-04 205035" src="https://github.com/user-attachments/assets/117907ee-129d-4e71-9849-e1ad82c8e12d" />

<img width="450" height="300" alt="image" src="https://github.com/user-attachments/assets/ae4fea17-b81b-41f3-b462-e886c8cc1a4c" />

---

**Feature 3:** *Maps API - Emergency map for brigadist shortest path*  
**Explanation:** The emergency view shows a map, where you can see the location of the brigadist assigned to help you, while also calculating the shortest path for him to arrive to you.
**Justification:** this feature uses data, in this case the location of the reported emergency and the brigadist's, to calculate a path for help to arrive, which is not just useful, but calms the person in need because he knows someone is comming and where he/she is. 

![Imagen de WhatsApp 2025-10-04 a las 21 04 37_74e5f1c5](https://github.com/user-attachments/assets/30f0a42d-7d42-49b9-b14a-ebcf58e38f91)

---

**Feature 4:** *Carousel of recommended videos*  
**Explanation:** Displays a dynamic carousel on the Home screen with recommended videos, allowing users to easily explore relevant content of the app, displaying how many likes each video has.  
**Justification:** It improves **usability and engagement**, making content discovery faster and visually attractive. 

<img width="700" height="550" alt="Captura de pantalla 2025-10-04 204311" src="https://github.com/user-attachments/assets/34918a2c-a9f0-4ffe-91fe-b002fb154021" />

---

**Feature 5:** *Button to go to the Brigade’s Instagram page*  
**Explanation:** Provides a shortcut from the home screen to the official Instagram of the Brigade, where people can find more information.  
**Justification:** It creates a more connected and interactive user experience by integrating social media presence directly into the app interface, making it **easy** for the user to find external information.

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/a39617e2-1081-4afe-88cd-e065adc6c34f" />

<img width="500" height="450" alt="Captura de pantalla 2025-10-04 204404" src="https://github.com/user-attachments/assets/18619bc0-251c-483b-aa23-6ed24de9223c" />

---

**Feature 6:** *Display key medical information during an emergency*  
**Explanation:** Load key user data during an emergency and display it in a clear way; 
**Justification:** imagine someone having an asthma problem and cannot breath, even less talk. He needs to quickly show he has an asthma conditions, thus  he shows the medical information view in the emergency view; its different from profile information because there you can see all information, email, name, doctor name, etcétera, while here you see in big letters the person's condition.

![emergency](https://github.com/user-attachments/assets/b4b5a4a7-add6-4182-8fa7-85aecaacb6f5)

---

**Feature 7:** Video filtering and smart search
**Explanation:** In the video section you can filter videos depending on their category and search by topics
**Justification:** Improves UX by making browsing videos easier, helping the user find quicly what he/she desires.

<img width="620" height="600" alt="image" src="https://github.com/user-attachments/assets/c4f7f9bb-8fc3-4e51-a253-a57860c3f12e" />

<br>

---

**Feature: 8** *Auth0 authentication (login and account creation)*  
**Explanation:** The app integrates **Auth0** for secure authentication, managing login, token verification, and session control.  
**Justification:** This feature ensures **secure access and identity verification**, protecting user data and controlling who can use the app. 

<img width="420" height="600" alt="image" src = "https://github.com/user-attachments/assets/2924cffc-2578-4a25-9663-48de5e708a8b">

---

**Feature 9:** *Emergency call button*  
**Explanation:** When the SOS button is pressed, the app automatically opens the phone’s **external calling app** to contact the medical center (its currently linked to one of our phone numbers to not disturb the actual medical center with developement trials).  
**Justification:** It relies on an **external phone service**, integrating the system’s call functionality to provide an immediate real-world response.

![Imagen de WhatsApp 2025-10-04 a las 21 09 44_5459e712](https://github.com/user-attachments/assets/11b46a10-afd1-44d8-9d51-52afe3932738)
(When button is selected an immediate call triggers) 

---

**Feature: 10** *Brigadier chat*  
**Explanation:** The app integrates OpenAi to connect to a prompt of chatGPT in order to respond specific questions regarind the application, the brigadier, and what to do during any emergency.
**Justification:** This feature ensures **proper assistant for students and faculty** during any emergency

<img width="420" height="600" alt="image" src = "https://github.com/user-attachments/assets/2924cffc-2578-4a25-9663-48de5e708a8b">

---

**Backend-Driven Features**
Considering our data is stored in an external service, Firebase, we list all functionalities that in different ways connect to it. This functionalities would not work without internet, thus we planned for eventual connectivity scenarios to manage data during and after connectivity loss. 

| **Feature** | **Description** | **Justification** |
|--------------|-----------------|----------------|
| **Update profile** | Sends modified user data to Firebase via the Adapter. | Keeps data synchronized and supports authentication workflows. It is key since any student who has any change in his/her medical record or needs must be easily and quickly updated |
| **Fetch profile data from backend** | Loads user profile data for the Profile view. | Enables personalized display, linked to both authentication and UX. |
| **Fetch videos from backend** | Retrieves video content both for the Home and Videos section. | Supports both the smart feature (recommendations) and user experience improvement. |



# 4. Eventual Connectivity Solutions (EC)

## Kotlin

### 1. Real-Time Network Monitoring
- Uses `ConnectivityManager.NetworkCallback` to monitor connectivity changes in real time.  
- Detects when the device goes online/offline and updates the UI accordingly.  
- Implemented in both Chat screen and Videos screen.  

### 2. Firebase Automatic Sync
- With Firebase persistence enabled, writes made offline are automatically queued and synced when connection is restored.  
- No manual retry needed; Firebase handles it automatically.  
- **Example:** Emergency alerts created offline are automatically sent when connection returns.  

### 3. Offline Message Handling in Chat
- Messages sent offline are marked as "pending" and stored locally.  
- An offline banner appears with retry and emergency tips options.  
- When connection is restored, users can retry sending pending messages.  

### 4. Graceful Offline Behavior
- Videos screen detects offline status and disables video preloading when offline.  
- Cached videos remain playable offline.  
- Chat shows clear offline indicators and fallback options.  

### 5. Error Handling with Retry
- Network errors are detected and handled gracefully.  
- Retry mechanisms allow users to resend failed operations when connection is restored.  

## Flutter

### EC scenario 1: Authentication
|**Category**|**Description**|
|-----------------|--------------------------|
| **Event description** | User attempts to log into the application|
| **System response** |Let the user enter using the last login (local session); load the user profile from local cache (in-memory LRU, then SharedPreferences key user_profile_<email_norm>).|
| **Possible Antipatterns** | REDIRECTION W/O CONNECTIVITY CHECK: this is possible beacuse for login we use auth0 |
| **Caching + Retrieving strategy** |If there’s no internet, first check SharedPreferences for the flag sb_has_logged_before.|
| **Storage Type** |Shared Preference|
| **Stored data type** |String for the email of the user and Bool to show if the person had already login|

<img width="1138" height="580" alt="image" src="https://github.com/user-attachments/assets/e6cc7c34-b5f0-4555-99ae-f9bae81539f0" />


### EC scenario 2: color theme change on light change
After discussion with our teacher we evidently conveyed that it was not necesarry to evaluate this feature with or without connectivity, which makes total sense as it just uses the phone's light sensor. 


### EC scenario 3: Map
Take into account the app has 2 maps (one is the normal one, accessed through the navigation bar, the other appears after declaring an emergency). For the normal one uses 2 storage methods, meanwhile the second only uses cache; see "Storage Type" for details.
|**Category**|**Description**|
|-----------------|--------------------------|
| **Event description** | User wants to see the map to check campus' meeting points|
| **System response** | The map stills displays, but only a few meters around the campus (it is being stored locally). The current location is still displayed, but it remains still, since it cannot continue to be tracked without internet. In the emergency map the same happens, and by default the location of the brigadier is the medical center |
| **Possible Antipatterns** | 1, 4, 7 |
| **Caching + Retrieving strategy** | Cache - Network failling, back to cache (1st map is fetched from internet, if connection is lost we go to the cache) |
| **Storage Type** | Shared preferences  |
| **Stored data type** | Key-value `<string, string>` |


### EC scenario 4: User Profile
|**Category**|**Description**|
|-----------------|--------------------------|
| **Event description** | User wants to se ando make modification to his profile|
| **System response** | The system save it and then when it has internet it is update on firebase  |
| **Possible Antipatterns** | LOST CONTENT: you do not show the content because yo can not retrieve it form firebase |
| **Caching + Retrieving strategy** | We use an in-memory LRU cache for fast reads, and we also persist the profile locally (e.g., SharedPreferences under user_profile_<email_norm>) to ensure it still exists after the app is closed or restarted. |
| **Storage Type** | Shared Preference|
| **Stored data type** | Key-value `<string, string>` |

<img width="895" height="427" alt="image" src="https://github.com/user-attachments/assets/7aad803c-4811-4ede-b9e2-49ffd33939fb" />


### EC scenario 5: Chat
|**Category**|**Description**|
|-----------------|--------------------------|
| **Event description** | The user wants to use the brigade chat (both in the normal chat and in emergency chat) for a request|
| **System response** | Because without internet we cannot access OpenAI's endpoint, the app sends a fallback response, which is a generic menu with the main scenarios we can handle |
| **Possible Antipatterns** | 1, 3, 4, 7, 8|
| **Caching + Retrieving strategy** | No cache strategy was implemented |
| **Storage Type** | No local storage was implemented (the fallback anwsers are set by default, saved in string variables) |
| **Stored data type** | d`<string, string>` |


### EC scenario 6: Videos 
|**Category**|**Description**|
|-----------------|--------------------------|
| **Event description** | The user wants to see a video |
| **System response** | The app shows the normal video catalog as regular (internet lost is notified, but videos still work) |
| **Possible Antipatterns** | 1, 2, 4, 6|
| **Caching + Retrieving strategy** | Cache then network - all videos are uploaded to cache when the app starts, thus a connection loss does not affect the videos; they are shown always from cache initially |
| **Storage Type** | mp4 videos are in cache - thumbnails are in app-specific files|
| **Stored data type** | JSON files (metadata, like title and likes) - mp4 (images and videos) |


### EC scenario 7: Brigade IG page
|**Category**|**Description**|
|-----------------|--------------------------|
| **Event description** | The user selects the "Learn more" button to find out more information about the student brigade|
| **System response** | Because without internet one cannot access IG, the app would detect the connection loss and redirect to a new view page, where it notifies that internet was lost, and we would furtherly add more information about the brigade. |
| **Possible Antipatterns** | 2, 3, 4, 6, 8|
| **Caching + Retrieving strategy** | None was used |
| **Storage Type** | None was used|
| **Stored data type** | No data was stored|


### EC scenario 8: Authomatic call when reporting an emergency
As described in features, we developed a system such that an authomatic call to the university's medical center is triggered when reportin an emergency. In this case it works perfectly with and without internet, thus we did not changed it. 


# 5. Multi-threading / concurrency strategy 

## Kotlin

### 1. Kotlin Coroutines with Dispatchers
Uses coroutines with `Dispatchers.IO` for disk and network work, and `Dispatchers.Main` for UI updates. Switches between dispatchers using `withContext()`.  
**Example:** Video preloading runs on `Dispatchers.IO` and switches to `Dispatchers.Main` to update UI.

### 2. ViewModel Scope Management
Uses `viewModelScope` for lifecycle-aware coroutines in ViewModels. Cancels automatically when the ViewModel is cleared.

### 3. Thread-Safe Cache Management
Uses `synchronized` blocks for thread-safe LRU video cache management to prevent race conditions.

### 4. Background Processing
Network calls and heavy operations run in background coroutines while keeping the UI responsive

## Flutter

### Data base access
All queries sent and received from the database are done through the "adapter", as explained in the previous sprint. All services that this component provides are done using concurrency strategies (i.e. all functions), thus ensuring good concurrency management in our data. We prefer to explain it generally since there are way to many queries to the database; examples are fetching and changing users' data, emergency reports, videos fetching, among others. The main strategy applied was "async with future", in which we sent all processes related to data base queries to future execution time, when the main thread is free. 

### Auth0

The Auth0 flow employs Future/async because its operations are inherently I/O-bound—network interactions with Auth0, secure-storage reads and writes, connectivity checks, SharedPreferences access, and offline-queue synchronization. In Flutter/Dart, such tasks are asynchronous to preserve UI responsiveness. Awaited results enable accurate state transitions (e.g., restoring a session, exposing a “Continue” option, presenting login/sign-up, or enforcing first-time online requirements), while unawaited(...) is used to preload the user profile without blocking navigation. Although continuous, multi-event updates would warrant a Stream, single-shot actions such as login and restore are appropriately handled with Future.


# 6. Local storage management strategy

## Kotlin


### 1. SharedPreferences for User Preferences
- Stores theme mode (Light, Dark, Auto) in SharedPreferences.  
- Persists across app restarts.  
- File: `theme_preferences`.  

### 2. SharedPreferences for Authentication
- Stores Auth0 credentials in SharedPreferences.  
- Allows automatic login on app restart.  

### 3. Firebase Offline Persistence
- Firebase Realtime Database offline persistence is enabled.  
- Automatically caches data locally and syncs when connection is restored.  
- Users can read cached data and queue writes while offline.  

### 4. Compose State Persistence
- Uses `rememberSaveable` to persist UI state (chat messages, input fields, votes) across configuration changes (e.g., screen rotation).  

## Flutter

### Map meeting points
We implemented 2 maps. One is accessible through the apps navigation bar, which shows you the campus, your current location and the meeting points around campus. We now developed a local storage strategy to store the meeting points because they are always the same, they do not change. The rest is explained in the cache section. The other map does not use any local storage strategy.

### Auth0
SharedPreferences is used alongside Auth0 to persist only non-sensitive, lightweight state that improves UX and enables the “offline-light” flow. Specifically, it stores a boolean flag indicating that the user has successfully signed in before (to allow “Continue offline” when there’s no network) and the last email used (for prefill and hints), providing fast key-value reads at startup without initializing a database

### User Profile
We use SharedPreferences to keep a tiny, non-sensitive snapshot of the user profile (normalized email + a few fields) because it’s fast, simple, and persists across app restarts—perfect for instant UI and offline mode. It’s stored in the app’s private sandbox (not accessible to other apps), so the data isn’t publicly readable.



# 7. Caching strategy

## Kotlin

### 1. Video Caching with LRU Eviction
- Caches up to 2 videos using a Least Recently Used (LRU) strategy.  
- Maximum cache size: 70 MB on disk.  
- Automatically removes oldest videos when the limit is reached.  
- Allows offline playback of cached videos.  

### 2. Image Caching with Coil
- Memory cache: 25% of available app memory.  
- Disk cache: 2% of available disk space in a dedicated image cache directory.  
- Speeds up image loading by serving from cache.  

### 3. Video Preloading
- Preloads the most recently viewed videos in the background.  
- Preloaded videos start playing faster when opened.  


## Flutter

### Map image
We implemented 2 maps. One is accessible through the apps navigation bar, which shows you the campus, your current location and the meeting points around campus. We now developed a caché strategy for certain tiles (pieces of the map) to be stored in cache, thus, in case the internet goes down, this can still be visible in the map. The current location is the last reported one, and the meeting points are not in caché, they are in local storage.

For the other map, which is implemented in the emergency view (opened when an emergency is reported), the same idea stands, some tiles are stored in the cache. The current location is still the last one reported, and the brigadie's location is the universiti's medical center. 

### User Profile
Our LRU cache keeps recent user profiles in memory (keyed by normalized email). Each access promotes an entry; when full, it evicts the least-recently used. Reads hit LRU first for O(1) speed; writes update it immediately so the UI reflects changes instantly. It’s in-memory (cleared on app restart), paired with persistent storage for durability.






