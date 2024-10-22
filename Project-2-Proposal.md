### **Project Title: Memory Lane - A Visual Journal**

#### **Purpose:**
Memory Lane is an SPA (Single Page Application) designed to help users explore their Facebook photo memories in a new way. Using the Google Vision API, the app will analyze their photos to extract meaningful data like objects, places, or emotions detected. It will then organize and visualize these insights to help users relive special moments or even track trends, such as the most frequent places or people appearing in their memories.

#### **Key Features:**
1. **Facebook Login and Image Retrieval:**
   - Users will log in with their Facebook account and allow the app to access their photos.
   - The app retrieves photos that have not yet been processed and saved in the Google database (Firestore or Datastore).

2. **Image Processing:**
   - Each image will be passed through the Google Vision API to detect:
     - Objects (e.g., cars, pets)
     - Locations (e.g., landmarks)
     - Faces and emotions (e.g., happiness, sadness)
   - The app will store the results along with the photo URL in the database.

3. **Visual Insights:**
   - After processing, the app will generate a dashboard that presents a breakdown of:
     - Common objects (e.g., how many pictures feature "cars," "trees," etc.)
     - Frequently detected emotions (e.g., "Happy" in 50% of photos)
     - Frequent locations (e.g., landmark detection from travel photos)

4. **User Interaction:**
   - The user can explore their photos based on these detected insights.
   - Clicking on a category (e.g., "Happy" moments) will display the relevant photos.

#### **Technology Stack:**
- **Frontend**: React (ERN) for building the interactive UI.
- **Backend**: Node.js with Express for server-side logic.
- **Database**: Google Firestore for storing the processed image data.
- **Cloud Platform**: Google Cloud Run or GAE for deployment.
- **API**: Facebook Graph API for image retrieval, Google Vision API for image analysis.

#### **Proposal Mockup:**
- **Login Page**: Facebook authentication.
- **Dashboard**: Once logged in, users will see a summary with categories (Emotions, Objects, Locations).
- **Detailed View**: Clicking on a category will display a grid of relevant photos, with detected labels shown below each photo.

This idea brings innovation by not only processing images but also presenting meaningful insights about users’ memories in a visually engaging way.