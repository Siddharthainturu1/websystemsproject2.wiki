### Description of the Project

#### **History of Commits**:
- Include screenshots showing the history of your commits on GitHub. These will show the evolution of your project and how each step is tracked and version-controlled.

#### **Screenshots of Issue Board**:
![image](https://github.com/user-attachments/assets/484484bc-16cd-4a45-ab81-282d6b0cc8a1)

![image](https://github.com/user-attachments/assets/d7cb3265-a42a-4a9b-bc05-bfa8816ca6bb)

![image](https://github.com/user-attachments/assets/4a729856-c53d-4ac0-b8ae-3345bde50f96)

![image](https://github.com/user-attachments/assets/942efceb-7f84-431f-b5df-caba9aef12e3)

![image](https://github.com/user-attachments/assets/9722eebf-3046-48eb-b090-2e3aaaac8fed)



---

### **List of Major Code Files and Their Functions**:

1. **`frontend/` Directory**:
   - **`index.html`**: The main HTML file, responsible for the basic structure and layout of the front-end of the application.
   - **`style.css`**: Contains all the styles for the application, including layout, colors, fonts, and responsiveness.
   - **`app.js`**: Handles the JavaScript logic for the front-end, including fetching and displaying images, handling user interactions, and sending requests to the backend.
   
2. **`backend/` Directory**:
   - **`server.js`**: The main entry point for the back-end. It runs the server and handles incoming requests for image processing, authentication, and communication with the Google Vision API.
   - **`config/serviceAccountKey.json`**: Contains the credentials for Google Cloud, necessary for connecting to the Google Cloud services and API.
   - **`imageProcessing.js`**: Handles the logic for processing images, interacting with the Google Vision API, and returning the results to the front-end.

3. **`database/` Directory**:
   - **`database.js`**: Manages connections to the Firestore database, where the user data, image metadata, and generated results are stored.

4. **`models/` Directory**:
   - **`userModel.js`**: Defines the schema for user data, including the structure for storing user information like photos and emotional tags.

---

These files together form the structure of the application, where the front-end communicates with the back-end to process images and store the results in the database. Each component plays a key role in ensuring the smooth functionality of the application, from user interaction to data processing and storage.

