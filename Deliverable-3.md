# 1. Architecture & Data #

### 1.1. Deployment Diagram ###
![Nico](https://github.com/user-attachments/assets/265f82ef-ac73-40c5-aadf-f5e9f56128f0)  
This diagram explains how the system is deployed and how its different elements interact:

* **Web Client:** A browser-based interface that captures user gestures via the device camera. It sends user requests to the backend.
* **Server (Django-based):** Handles HTTP requests, processes gesture commands using AI, and manages the core business logic.
* **Database Server:** Stores persistent data such as user profiles, gesture logs, and user-song interactions.
* **External Servers (Spotify API):** Stores persistent data such as user profiles, gesture logs, and user-song interactions.

### 1.2. Component Diagram ### 
![gaby](https://github.com/user-attachments/assets/6312dc87-ff86-45f2-a3eb-f901f153938c)  
This diagram outlines the logical structure of the system and how its internal components interact: 

* **User Interface (InterfazUsuario):**  Captures real-time gestures from the user's camera
* **Gesture Processor (ProcesadorGestos):** Interprets gestures and converts them into system commands.
* **Backend Server (ServidorBackend):** Processes incoming commands, queries the database, and communicates with external music services.
* **Database (BaseDatos):**  Stores information about users, gestures, movements, and song interactions.
* **Music Service (ServicioMusica):** Interacts with the Spotify API to handle music playback.
* **Gesture Recognition Interface (IReconocimientoGestos):** Defines how gestures are recognized and interpreted.
* **Streaming Interface (IServicioStreaming):** Outlines methods for retrieving and playing music from external sources.

This modular design separates concerns and ensures clear communication between gesture recognition, backend logic, and music control.

### 1.3. Data Model ###
![daniel](https://github.com/user-attachments/assets/10d76736-147a-4c54-80ea-bfc01f610da2)
The data model defines the structure of the stored information and how entities relate to each other. Key tables include:

* **Users:** Stores user data such as ID, name, email, and password.
* **Songs:** Contains metadata about available songs (e.g., title, artist, album, genre, file path).
* **Gestures:**Lists all recognized gestures along with a description and the action each gesture performs (e.g., “next song”).
* **Movements:** Logs gesture detections, linking them to users and specifying accuracy and timestamp.
* **Interactions:** Records how users interact with songs (e.g., “like,” “skip”).

**Table Relationships**  
* Users are linked to Movements and Interactions, tracking their actions.  
* Movements connect a User to a Gesture, logging when and how it was detected.  
* Interactions register how users interact with Songs.  

# 2. Corporate Image
## Logo
![ChatGPT Image 24 abr 2025, 02_16_00 p m](https://github.com/user-attachments/assets/9c7b6589-c0b2-48e6-bfef-41497bc0dbc3)
## Slogan
* **Control music with gestures**
## Main Interface
![image](https://github.com/user-attachments/assets/f545f19a-6756-4fbc-8667-bf7bf4f754a9)




# 3. Repository 
# 4. Format for Acceptance and Usability Testing
# 5. Porgect management
## 5.1 Backlog
## 5.2 Weekly
## 5.3 Retrospective