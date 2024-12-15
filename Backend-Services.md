# Backend Services Documentation

## Purpose
This document details the configuration and usage of various backend services integrated into the GreenWay app. These services include Authentication, Cloud Functions, Database Security, Metrics/Analytics, and Remote Configuration.

## Authentication
**Purpose:** Configures and manages the authentication system for the app, including the methods used for user authentication and any custom rules or integrations.

### Authentication Usage
Authentication is used to verify user credentials during the login process and facilitate user account creation.

### Authentication Methods
- **Email/Password:** GreenWay uses email/password-based authentication for user account creation and sign-in. This method allows users to register, log in, and manage their accounts securely.

### Custom Authentication Rules
There are no custom authentication rules specified beyond the standard Firebase Authentication methods.

## Cloud Functions
**Purpose:** Overview of Cloud Functions used in GreenWay, including their triggers, code, and deployment process.

### Cloud Function: `getRandomTip`
The `getRandomTip` Cloud Function is used to fetch a random environmental tip from Firestore. This function uses a category defined by the user (which can be empty) to filter tips from the Firestore collection `tipsAndTricks`.

#### Function Trigger:
- The function is triggered when the user navigates to the "Tips and Tricks" page and clicks the button to get a random tip.
  
#### Cloud Function Code:
```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');

// Ensure Firebase Admin is initialized only once
if (!admin.apps.length) {
  admin.initializeApp();
}

// Cloud Function: Return a random tip
exports.getRandomTip = functions.https.onRequest(async (req, res) => {
  try {
    // Get the category parameter from the query string
    const category = req.query.category;

    // Reference to the Firestore collection
    const tipsRef = admin.firestore().collection("tipsAndTricks");

    // Base query
    let query = tipsRef;

    // Add a category filter if a category is provided
    if (category) {
      query = query.where("category", "==", category);
    }

    // Fetch documents matching the query
    const snapshot = await query.get();

    // Check if the query returned no results
    if (snapshot.empty) {
      res.status(404).json({ error: "No tips found" });
      return;
    }

    // Extract the "text" field from each document
    const tips = [];
    snapshot.forEach((doc) => {
      tips.push(doc.data().text); // Use "text" instead of "tip"
    });

    // Select a random tip
    const randomTip = tips[Math.floor(Math.random() * tips.length)];

    // Send the random tip as the response
    res.status(200).json({ text: randomTip });
  } catch (error) {
    console.error("Error fetching tips:", error);
    res.status(500).json({ error: "Internal server error" });
  }
});
```

**Deployment:**
The Cloud Function is deployed using FlutterFlow, which integrates with Firebase Functions to manage the deployment process. This allows the Cloud Function to be triggered based on user interactions within the app.

## Database Security

**How/where it is set:**
The database security rules are set by Flutterflow and Firebase.

**Rules:**
* Write/read access
* Delete/create access


## Metrics/Analytics
Metric 1 - Registration Rate - Use Google Analytics

Metric 2 - Net Promoter Score - Use the in-app survey and collect responses as custom events in Googel Analytics

Metric 3 - Daily Active Users - Measured in Firebase

Metric 4 - Click Through Rate - Use custom events to measure rate of clicks through the Golden Path

Metric 5 - Goal Completion Rate - Set up a custom event for goal completion

Metric 6 - Time from Last Login - Measured in Firebase

## Remote Configuration
No remote configuration is used in GreenWay.