## Purpose
Detail the structure and components of the app, both frontend and backend.

## Architecture Diagram:

This diagram demonstrates the structure of the GreenWay app when correctly functioning.
![demonstration](https://github.com/user-attachments/assets/0440b4cb-38be-4484-b1e7-4846e89dd92b)

## Frontend Architecture
The frontend of GreenWay is built primarily using FlutterFlow, a visual development tool that simplifies the creation of UI components and app pages. The architecture is designed to ensure modularity, maintainability, and ease of collaboration among team members.

Major Components
Pages: Each page in the app corresponds to a distinct screen or view. Pages in FlutterFlow are composed of various widgets and layouts to define the user interface and interactivity.

Widgets: FlutterFlow relies on a set of core widgets to build the app's interface:

* Button Widget: Used for user interactions, such as submitting forms or navigating between pages.
* TextField Widget: Enables users to input text, such as for login, registration, or data entry forms.
* ListView Widget: Displays a scrollable list of items, ideal for displaying data such as user-generated content or app resources.

UI Design: The visual design for each widget and page is initially created in Figma to ensure consistency and alignment with the app’s brand and user experience goals. Once the designs are approved by the team, they are implemented in FlutterFlow, where they are connected to the underlying functionality.

Libraries and Tools

* FlutterFlow: The primary tool for creating the frontend of the app, offering a drag-and-drop interface for assembling pages and widgets without needing extensive code.

* Flutter SDK: Although FlutterFlow generates the initial code, Flutter SDK is used for custom components and fine-tuning performance when necessary.

## Backend Architecture
The backend of GreenWay leverages Firebase tools, including Firestore for storing user credentials and related data, Firebase Authentication for verifying user credentials and facilitating sign-ins, and Firebase Analytics for collecting insights on app performance and user behavior.

### Key components
* Firebase
* Firestore NoSQL databse
* Firebase Authentication
* Firebase Analytics

### User authentication and account creation
* Purpose: Facilitates user sign in and account creation.
* Tool: Firebase Authentication, Firestore.
* Firebase Authentication: Verify user identity and direct user to the main page of the app.
    * Methods: Email and password.
* Firestore: Store user credentials and relevant information to create new user account
    * Key elements
        * Email: User email.
        * User name: Name of the user.
        * Photo URL: Photo URL of the image that user uploaded.
        * UID: User ID.
        * Account creation time: Time of account creation.
        * Satisfaction rating: User rating of the app.
        * Recommendation rating: User rating on how likely they will recommend the app to their friend.

### Firebase Analytics
* Record user activities.
* Record active users 
* Record user retention rate
* Record golden path completion rate
* Measure buttons press in pages and provide insights. 

