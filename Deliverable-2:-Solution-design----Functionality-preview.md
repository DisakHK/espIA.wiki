## 1. Architecture & Data ##

### 1.1. Deployment Diagram ###
![Nico](https://github.com/user-attachments/assets/265f82ef-ac73-40c5-aadf-f5e9f56128f0)  
This diagram illustrates the system's architecture, showing how different components communicate:

* **Web Client:** A browser-based client with a camera interface to capture user gestures.
* **Server (Django-based):** Processes HTTP requests from the web client.
* **Database Server:** Stores user data and authentication information using SQL.
* **External Servers (Spotify API):** Handles music requests and streaming.

### 1.2. Component Diagram ### 
![gaby](https://github.com/user-attachments/assets/6312dc87-ff86-45f2-a3eb-f901f153938c)  
This diagram represents the system's components and their interactions for gesture-based music control. The key components include:  

* **User Interface (InterfazUsuario):** Captures gestures from the user.
* **Gesture Processor (ProcesadorGestos):** Interprets gestures and sends commands.
* **Backend Server (ServidorBackend):** Processes commands and interacts with the database.
* **Database (BaseDatos):** Stores data related to users and their preferences.
* **Music Service (ServicioMusica):** Requests and plays music.
* **Gesture Recognition Interface (IReconocimientoGestos):** Provides methods for recognizing and executing gestures.
* **Streaming Interface (IServicioStreaming):** Defines methods for obtaining and playing music.

### 1.3. Data Model ###
![daniel](https://github.com/user-attachments/assets/10d76736-147a-4c54-80ea-bfc01f610da2)

* **Users:** Stores user information, including id_usuario, name, email, and password.  
* **Songs:** Contains details about the available songs, including id_cancion, title, artist, album, genre, duration, and file_path.  
* **Gestures:** Defines the recognized gestures, with id_gesto, name, description, and associated_action (e.g., "next song").  
* **Movements:** Records detected user movements, with id_movimiento, a reference to id_usuario, the id_gesto performed, a timestamp, and an accuracy level.    
* **Interactions:** Stores user interactions with songs (id_interaccion), linking id_usuario with id_cancion and the action taken (action, such as "like" or "skip").   

**Table Relationships**  
* Users are linked to Movements and Interactions, tracking their actions.  
* Movements connect a User to a Gesture, logging when and how it was detected.  
* Interactions register how users interact with Songs.  

## 2. Mockups ##
Main page: 
This will be the first place you will be taken to when you click on the page.
![image](https://github.com/user-attachments/assets/a3bb6f63-0ad0-41d1-ba5b-4f7848f7118a)
Manage song: 
Here you can add or delete your songs or playlist
![image](https://github.com/user-attachments/assets/4b124987-3a98-47f3-b7b8-01e4341c1a2f)
Login: 
Here you can link your account with our web
![image](https://github.com/user-attachments/assets/e1753957-aa7f-4528-9ab7-c404c750e2e5)

## 4. Video ##
A video explanation of the project advances, can be found at: [https://goo.su/LhiT](https://goo.su/LhiT)

## 5. Project management ##

### 5.1. Weekly Meetings ### 
**What did you do last week?**
* Implemented the camera with on/off functionality.  
* Added traditional music controls.  
* Created a section to add songs.  
* Designed a registration and login screen.  

**What are you going to do this week?**  
* Integrate a music service (Spotify, YouTube Music, etc.).  
* Implement gesture recognition.  
* Conduct usability tests on the interface.  
* Fix detected issues in the current implementation.  

**Are there any obstacles in the way?**  
* The method of integrating with a music service is still undefined.  
* Possible compatibility issues with different operating systems.  
* Gesture recognition has not been implemented or tested yet.  

### 5.2. Sprint Retrospective ###

**What should we continue to do?**  
* Maintain constant communication about progress and blockers.  
* Test each functionality before integrating it into the main version.  
* Document every update in the wiki.  

**What should we start doing (process improvements)?**  
* Perform integration tests with music services early.  
* Prioritize the implementation of gesture recognition to avoid delays.  
* Create a guide for installation and usage on different operating systems.  

**What should we stop doing (process problems and bottlenecks)?**  
* Leaving the integration of services for the last stage.  
* Failing to document technical issues encountered during development.  
* Relying only on one operating system for testing.  

### 5.3. Requirements Status ###

| Requirement | Status | Assigned To |
|-------------|--------|-------------|
| Implement camera | Done | Team |
| Traditional music controls | Done | Team |
| Add songs manually | Done | Team |
| Registration/login screen | Done | Team |
| Connect to a music service | In Progress | Daniel |
| Implement gesture recognition | In Progress | Nicolas |
| Usability testing | In Progress | Gaby |
| Improve user interface & design | In Progress | Tomas |