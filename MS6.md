# [Project track of tasks:](https://github.com/orgs/DevGargolas25/projects/2)
# UI/UX Design Decisions

In this micro-sprint we define the key design decisions regarding UI/UX interfaces for our app solution. We throughly explored other solutions for similar problems already implemented to guide ourselves on how to make our application appealing to the user, while maintaining an easy level usage, thus guaranteeing our solution's pratical usage and aesthetic excellence. Some consulted solutions were:

- [For the images](https://storyset.com/illustration/first-aid-kit/pana)
- [For the layout](https://www.behance.net/gallery/225232283/AlertMe-An-IncidenceEmergency-Report-Mobile-App?tracking_source=search_projects|emergency+app&l=14)
- [For the colors and styling](https://thesoftwaredesignlab.github.io/Senecare/)


**Big thanks to our teacher Vívian Gómez for sharing her experience in Senecare's development, guiding us through our design decisions and giving us constant feedback.**

##  Colour palette and its rationale


**Why color matters in health and wellbeing applications?**

- **Trust and anxiety reduction:** In health-related contexts, colors are not just decoration. They strongly shape how users perceive credibility, calmness, and ease of use. A well-chosen palette can reduce anxiety and foster confidence in the app, specially during emergencies, when panic, nervousness and stress must be controlled to not make any mistakes and act properlly.

- **Emotional support through visuals:** Calming and welcoming tones can make users feel more comfortable when reporting symptoms or checking their wellbeing. We need users to trust the app, feel more safe just by having this quick, simple, useful app.

- **Guiding attention and usability:** Colors structure the visual hierarchy — they indicate where to look first, which buttons to tap, and which information is most important. This reduces cognitive load and improves the flow of interaction. 

With this considerations in mind, and taking into account the reviewed existing apps, we choose the following pallete:

| Color / Tone | Psychological Meaning | How it Supports a Health/Wellbeing App |
|--------------|--------------------------|-----------------------------------------|
| **Soft teal / turquoise (green-blue)**  <br>`#75c1c7 and 99d2d2` | Combines the calmness of blue with the healing and renewal of green. Conveys freshness, serenity, and balance. | Creates a sense of safety and calm, lowering user stress when entering personal health data. Signals trustworthiness and wellbeing. |
| **Green shades**  <br>`#60b896` | Associated with growth, balance, recovery, and nature. | Reinforces the idea of health, prevention, and healing rather than rigid medical treatment. |
| **White / light neutral**  <br>`#f7fbfc` | Communicate clarity, cleanliness, simplicity, and transparency. | Keep the interface uncluttered and readable. Suggest “clean space,” which builds trust when sharing sensitive information. |
| **Light Coral / dark salmon colour (Soft warm accent)**  <br>`#f1ac89` | Adds friendliness, warmth, optimism, and a human touch without overwhelming the interface. | Useful for highlighting confirmations or positive feedback (“Report submitted successfully”) in a reassuring, non-alarming way. |
| **Red pastel (Emergency button)**  <br>`#e63946` | Red is known to be aggresive, impactful, inmeadite attention capturer. | This color would only be used for the emergency button and further views of emergency assistance. We needed it to capture the users attention for easy finding during emergencies, but we used a pastel tone not to disrupte the rest of the app |
| **Moderate contrast (dark gray for text)**  <br>`#333333` | Ensures readability and accessibility through contrast with lighter tones. | Helps users clearly see buttons, icons, and text, which is essential for trust and usability in health apps. |


## Fonts
We chose Poppins as the main font for the application because of its modern, rounded sans-serif style, which balances professionalism with friendliness. In the context of a health and wellbeing app, typography must be highly legible under stress while also feeling approachable, so users can quickly read instructions and interact without confusion.


## Icons and images

### Icons

- **Consistency and recognition:** We chose simple, rounded, flat-design style icons because they are immediately recognizable and easy to interpret at a glance. This reduces cognitive effort, which is crucial in a health-related context.

- **Clarity over decoration:** Icons were selected for functionality rather than aesthetics alone. They guide users through the interface and reinforce navigation without adding visual noise, while merging appropiatelly with the apps style (color pallete, font), maintaining the apps harmony. 

- **Approachability:** The soft and friendly style of the icons makes the app feel less intimidating. This is important in wellbeing apps where users might already feel anxious.

### Images

- **Consistency with color palette:** Images and illustrations match the chosen palette (soft teal, greens, neutrals, and warm accents), ensuring the app feels cohesive and professional.

- **Human-centered focus:** The illustrations and images we used convey a friendly, clean, minimalistic style. They humanize the app, showing relatable people and scenarios rather than abstract symbols, inviting people to empathize with the app. 

- **Emotional connection:** Visuals were chosen to evoke positivity, support, and trust. Instead of clinical or technical imagery, the style depicts warmth and care, making the app feel like a supportive tool rather than a medical system. We aim for people to relate with the illustrations, calm, relaxed people receiving the proper health care. 


## UI prototype

We add some pictures of the main visual sections of our mobile app prototype. We invite you to explore the following link for the complete Figma prototype: https://www.figma.com/make/RlfqKA4jwC0Dx5QWNVoMxd/Figma?node-id=0-1&p=f&t=Y08K2B0xj84vMaLn-0&fullscreen=1


## Navigational patterns

The navigation design of the app is centered around **clarity, accessibility, and speed**, ensuring students can quickly access both preventive and emergency resources. The structure follows a **home-first orientation** with a bottom navigation bar for constant access to core features.

### Home Screen
- **Greeting section**: A personalized message (“Hi *Name*!”) appears at the top to create a friendly and welcoming environment.  
- **Profile management**: On the top-right corner, users can find a button to edit their personal information, ensuring easy access to account settings.  
- **Brigade sign-up**: Below the greeting, a banner image directs users to join the student health brigade.  
- **Tutorial carousel**: A video carousel highlights emergency tutorial content directly from the home page, making preventive education prominent.  
- **Navigation bar**: At the bottom, a fixed nav bar provides access to the app’s five core sections.  

### **Navigation Bar**

### 1. Home (far left)
- Redirects the user back to the **Home Screen** described above.  
- Ensures that users can always return to a familiar starting point, maintaining a clear and consistent navigation flow.  


### 2. Map (left-middle)
- Provides **real-time location tracking**.  
- Highlights **emergency meeting points** on campus, helping users quickly orient themselves during critical situations.  
- Serves as both a preventive and reactive tool for safe navigation.  

### 3. Emergency (center button)
- The central action in the navigation bar for **fast accessibility**.  
- **Step 1: Confirmation widget**: When tapped, it prompts users to confirm the emergency call, reducing accidental triggers.  
- **Step 2: Emergency communication**: Upon confirmation, users are directed to a chat with a brigadier.  
- **Step 3: Live location sharing**: The chat interface includes a map showing the brigadier’s live location for real-time assistance.  

### 4. Chatbot (right-middle)
- Opens an AI-powered chatbot trained on **health guidelines and Uniandes-specific safety protocols**.  
- Users can ask health-related questions, receive instructions for emergencies, and access official university safety information.  
- Ensures **24/7 access** to reliable and context-specific support.  

### 5. Videos (far right)
- A **video section** dedicated to educational and preventive content.  
- **Search bar** at the top for targeted queries.  
- **Filter options** below the search (e.g., “Most viewed,” “Earthquake instructions”).  
- **Video carousel** for additional learning resources, keeping the interface consistent with the home screen.  
