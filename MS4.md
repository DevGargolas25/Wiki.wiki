### **1. Problem and Solution Descriptions**

**Problem description:**
At the university, emergencies are currently reported mainly through phone calls to the student brigade. This method is not fast nor effective, and in critical moments where every second matters, communication delays can put people at risk and reduce the impact of the response. Thus, we want to address such communication, coordination and logistic issues in the student brigade.

**Solution description:**
A digital application that allows students to quickly request help from the brigade through their phones. The system would provide precise location data, allow faster communication and notify the closest responders, making emergency attention more efficient and reliable across the campus. With multiple features focused on our main client, our app will improve not just the way students communicate with the brigade, but how the  brigade coordinates itself, evaluates its effectiveness, and integrate them with the whole university emergency response team, especially the health center. 

### **2. Extra Persona (Analytics Persona)**

In our previous MS we decided to have 3 personas (student, brigadier, brigade coordinator). Considering what we learned during class, and considering the recommendations of our teacher, we consider the **brigade coordinator as the Analytics persona**, since all the value this persona can get from our solution involves data process and exposition, rather than direct features. For this reason, we decided to update the description of this persona based on the previous specification made on MS3. Furtherly, we want to describe another persona, the **Nursery**, which would take the brigades coordinator place as he becomes our new analytics Persona. 

<img width="852" height="902" alt="brigadier_admin drawio" src="https://github.com/user-attachments/assets/5105236f-9ae4-4e88-b80a-fd7f9ca5dac4" />

### **2. Extra Persona (nursery Persona)**
<img width="852" height="902" alt="image" src="https://github.com/user-attachments/assets/1c656695-f639-4b50-8869-09310826138a" />


### **3. PAS Diagram**

1) For a student persona:
- P: I need a way to easily and quickly communicate with the student brigade in case I'm having a health emergency
- A: Last time something like that happened, I called a classmate who tried to use the phone, but he didn't know the extension so he rushed to call security
- S: Have an app  in my cellphone where I can easily click a button and report my emergency, thus the whole brigade is notified and the nearest person can help me

2) For a student persona:
- P: During any health emergency (like an asthma or epileptic attack) people need to know my health information so they know how to assist me, but logically communicating in such situation is becomes a nightmare
- A: I've tried to always be with someone who knows me so he can communicate for me, but it is hard to always accomplish. I also try to carry with me cards with my health information, but it can be though to communicate I have them or even give them myself.
- S: Have an app that know my health information, thus when I report my issue, the student brigade easily know my how to help.

3) For the supervisor persona:
- P: I need a way to consolidate all brigade information (availability, incidents, and reports) so I can provide precise updates to university leadership.
- A: Right now, I gather data from fragmented sources like WhatsApp, emails, and spreadsheets, which takes a lot of time and creates errors or delays in communication.
- S: Have an app that centralizes incident reporting and brigade availability in real time, so I can generate accurate reports quickly and improve communication with leadership.

4) For the supervisor persona:
- P: During big incidents, I need real-time visibility of brigade availability and response actions to coordinate efficiently.
- A: Currently, I rely on manual calls and messages with the brigade, which leads to confusion, stress, and loss of valuable time during emergencies.
- S: Have an app that shows me in real time which brigade members are available and responding, so I can coordinate resources effectively and reduce delays.

5) For the supervisor persona:
- P: I need to demonstrate the impact of the brigade to secure more budget and preventive resources.
- A: Preparing reports is slow because I must compile information manually from different sources, and sometimes I lack precise data to convince leadership.
- S: Have an app that automatically tracks incidents, responses, and outcomes, generating clear statistics and visualizations I can present to leadership to secure support and funding.

6) For a nursery persona:
- P: When there’s an emergency, I need to communicate with the medical team right away, but calls or WhatsApp often cause delays and confusion
- A: I usually try to call or send messages, but sometimes no one answers quickly, or the information gets lost between different chats
- S: Have an app that sends alerts instantly to both the medical staff and the brigades, showing who is actually available in real time

7) For a nursery persona:
- P: In critical moments, I need instant access to my patient’s medical history — allergies, conditions, medications — but it’s not always at hand
- A: Right now I have to check different systems or even paper records, which wastes time and could put the patient at risk
- S: Have an app that immediately shows me the most important information when reporting an emergency, so I can act faster and more safely

8) For a brigadier persona:
- P: Although there are phones on display around the university, students often don’t know how to use them during an emergency. They get confused with the extensions or hesitate, which delays the alert reaching me as a brigadier.
- A: Currently, I depend on students figuring out how to use the phones, or on someone running to security for help. This means I usually get notified late, with incomplete information.
- S: Have an app that allows students to trigger an alert instantly from their own phone, without needing to find or understand the campus phones. The alert includes location and key medical details, so I can respond faster and more effectively.

9) For a brigadier persona:
- P: When emergencies happen, I lose valuable time trying to figure out whether the student has chronic conditions like asthma, epilepsy, or hypertension that affect how I should treat them.
- A: Currently, unless the student carries a health card or bracelet, which many don’t, I have no way of knowing. That means I must give generic first aid, which might not always be the safest option.
- S: Have an app that displays the student’s pre-registered health information as soon as the emergency is reported. The system highlights only the most relevant details depending on the case, such as allergies, seizure history for epilepsy, so I can act faster and more accurately.

10) For a brigadier persona:
- P: When emergencies happen, I struggle to find the exact location of the person that needs help.
- A: I try to talk with the caller and spend time making out what they are saying and finding out the location of the person.
- S: Have an app that displays a map with the student’s and my exact location to navigate the campus more easily.

11) For a brigadier persona:
- P: When emergencies happen, I often spend valuable time waiting while we coordinate what to do with the other brigadiers, and I often times arrive to a situation that has already been solved by another brigadier.
- A: We communicate through phone calls and WhatsApp to figure out who can attend the situation.
- S: Have an app that automatically decides which brigadier should attend what situation and notifies said brigadier. 
12) For a student persona: 
- P: I have some recurrent seizures episodes triggered by stress, lack of sleep, or environmental conditions (flashing lights, heat, noise). Without proper awareness, people around them may not recognize early warning signs, missing the chance to prevent escalation.
- A: Ignore early symptoms until the seizure starts, use a proactive system to recognize and manage triggers in advance.
- S: An application that has a pre-seizure warning log where students can register their symptoms like dizziness and give some recommendations about the environment.  

### **4. Context Canvas**

Take a closer look at this link: https://drive.google.com/file/d/1S5qf1B5be3TrVQMO3LmQq17MVZRgOqTq/view?usp=sharing

![Context Canva](https://github.com/user-attachments/assets/464b7f1d-0114-4d4f-81bf-00f85ae5bc98)


### **5. Business Questions**
#### **Type 1: App's telemetry**
- **What is the average response time when sending an emergency alert?** This question measures system performance, it is telemetry because it tracks a technical metric.
- **What app module crashes more frequently?** This question measures the points of failure of the app, it is telemetry because the data comes from the app.

**Justification**: These questions relate directly to app telemetry because they measure the app’s internal performance and stability. The data helps developers detect failures or bottlenecks and improve reliability without involving the end user directly.

#### **Type 2: Direct user experience improvement**
- **How often do users update their medical history in the app per month?** This question directly impacts the users, it measures an action that an user make. It could generate a remainder for the user to keep the medical information updated.
- **How long does it take for the nearest brigadier to respond to an emergency alert after the user sends it?** By knowing the response time we can inform the person who is having the emergency how close help is, thus helping him relax and know aid is on its way.
- **How many seconds does it take for the dynamic and predictive maps to generate an evacuation route in an emergency?** In an emergency seconds are priceless. By knowing how much time it takes to create an emergency route, we can inform the user which way to take. This is crucial because during certain emergencies (such as an earthquake) all users would want to use the same feature, but sending them through the same route at the same time would be fatal, thus we need to understand how to process request in order and the time it takes such that information is updated.
- **How many times has a brigadier accessed the dynamic map of medical resources during emergencies in the last 30 days?** This question measures brigadier engagement with a feature of the map. If the brigadier is not using the map, a notification could work as a remainder.


**Justification**: These questions focus on the user’s direct interaction with the app. By measuring how fast or frequently critical features are used, the insights can improve daily usability and ensure users perceive the app as effective.

#### **Type 3: Feature analysis**
- **In the last month, which emergency features have shown the highest and lowest adoption rates?** This question helps to identify which features the users value the most and the lowest. It belongs to analysis because it informs decisions about improving or removing functionalities.
- **Which core features are used less than 3 times per week?** If a feature has low usage it is necessary to understand if it is working as intended or it needs redesign.
- **What is the average response time when using medical history via NFC, and how does it vary by device?** The performance of this feature is critical in an emergency. This question answers if the performance of the feature meets the standards.
- **What percentage of students have enabled location permissions for the app?** This question relates to the permissions needed by the application to work properly. If an user does not have the permission enabled, a notification could be used so the user activate the permissions.

**Justification**: These questions evaluate how features are being adopted and whether they meet performance expectations. The answers will help the team decide if features should be kept, modified, or removed, guiding the evolution of the app.

#### **Type 4: Benefits from data**
- **What are the most common emergencies?** Insurance companies would be interested in the most common emergencies that occur in the university so they can offer a specific insurance for the students and for the university.
- **What campus areas have the highest frequency of emergency reports?** This question help the university identify where are emergencies happening and investigate if the number is very high. If lot of emergencies happen in the same area, preventive measures could be applied.
- **Which student demography is more prone to having an emergency** This question help the university identify what type of student is having more emergencies. This could help the university help the students to adapt to their needs and keep them safe.

**Justification**: These questions explore patterns in the collected data that, while not directly improving user experience, can provide value to third parties such as insurers or campus safety planners.

#### **Type 5: Mixed types**
- **How does the average response time for emergencies assigned through the Automatic Assignment System compare to the response time for unassigned emergencies?** This question combines telemetry and feature analysis to measure the system performance and the impact on how quickly users get help.

**Justification:** This question combines telemetry, user experience, and feature analysis. It helps both improve the feature and validate its real impact.


### **6. VD Map**
![VDMap](https://github.com/MrRobot138/temporalll/blob/c9bcf24f14b7faf71b3b2e3350b969365844183c/VDMapBrigAid.drawio.png)