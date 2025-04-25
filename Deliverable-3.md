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
## Overview

This repository hosts the development of **espIA**, a project focused on integrating gesture recognition with music playback functionality. The goal is to allow users to control music (play, pause, next, previous) through intuitive hand gestures, ultimately integrating with popular platforms like Spotify.

## Current Status

As of now, the repository contains an **enhanced version of the front-end interface**. This version includes:

- A basic music player interface
- Camera toggle functionality
- Buttons for play, pause, next, and previous song navigation
- Preliminary styling and layout improvements based on early usability feedback

The **gesture recognition model** is still under development and has **not yet been integrated into the front-end**. Initial standalone testing of the model has been conducted and results are being evaluated for accuracy and user-friendliness.

## Next Steps

- Complete the integration of the gesture detection model with the front-end interface.
- Refactor the player controls to respond to recognized gestures.
- Continue improving UI/UX based on user feedback.
- Prepare for testing with real music APIs such as Spotify once gesture control is stable.

# 4. Format for Acceptance and Usability Testing  
## Test Case 01

**Test Case ID:** `TC-espIA-001`  
**Test Scenario:** Navigation and basic interaction test of the music player interface.  
**Test Steps:**
1. Open the web-based player interface.  
2. Turn the camera on using the provided button.  
3. Use the play, pause, next, and previous buttons to control playback.  

**Test Data:** A playlist with at least three songs loaded in the system.  
**Expected Result:**  
The user is able to successfully toggle the camera and control music playback using the interface buttons without errors.  

**Actual Result:**  
All users were able to perform the actions. Some noted confusion caused by separate play and pause buttons.  

**Pass/Fail:** **Pass**  
**Comments:**
- Suggest merging the play and pause buttons into a single toggle button.  
- Improve the visual design of the interface.  
- Display more detailed song information (e.g., artist name and current song).

---

## Test Case 02

**Test Case ID:** `TC-espIA-002`  
**Test Scenario:** Evaluate gesture recognition functionality to control music playback without prior user instruction.  
**Test Steps:**
1. Activate the camera.  
2. Ask the user to try pausing, playing, and skipping songs using hand gestures only (no instructions provided).  

**Test Data:** Gesture recognition model trained to identify at least four distinct gestures (play, pause, next, previous).  
**Expected Result:**  
The system correctly identifies the gestures and performs the corresponding playback action.  

**Actual Result:**  
The model successfully detected gestures in most cases. Users suggested allowing multiple gesture alternatives per command to enhance intuitiveness.  

**Pass/Fail:** **Pass**  
**Comments:**
- Consider allowing multiple gesture variations for each function to enhance accessibility.  
- Provide visual or audio feedback upon successful gesture detection.  
- While functional, the interface design could benefit from aesthetic improvements.


# 5. Proyect management
## 5.1 Backlog
https://github.com/users/DisakHK/projects/2
## 5.2 Weekly

**What did you do last week?**
- Improved the styling and layout of the music player interface.  
- Added buttons for play, pause, next, and previous song navigation.  
- Implemented the camera toggle functionality in the front-end.  
- Conducted standalone tests on the gesture recognition model.  

**What are you going to do this week?**
- Begin integration of the gesture recognition model into the front-end.  
- Design visual feedback for gesture-based actions.  
- Continue evaluating the gesture model’s accuracy.  
- Enhance responsiveness of the UI components.  

**Are there any obstacles in the way?**  
- Accuracy of the gesture model in varied environments.  
- Integration complexity with the front-end.  
- Potential latency issues between gestures and UI response.  
- Need for further testing across different devices and browsers.

## 5.3 Retrospective

**What should we continue to do?**  
- Coordinate tasks among team members to avoid overlap.  
- Test components independently before integration.  
- Keep the repository and wiki updated with each change.  

**What should we start doing (process improvements)?**  
- Increase testing frequency on different platforms.  
- Set clearer deadlines for each development phase.  
- Document the gesture model's limitations and edge cases.  

**What should we stop doing (process problems and bottlenecks)?**  
- Delaying integration of essential features like gesture control.  
- Assuming functionality works without complete testing.  
- Ignoring potential cross-platform compatibility issues. 