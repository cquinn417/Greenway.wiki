## Purpose
Detail the structure of the Firestore database used in the app.

## Database Diagram
![database diagram](https://github.com/user-attachments/assets/81c96b9c-dd3b-4a8f-825c-ecff9957c178)


## Collections and Documents
**Purpose:** Description of each collection and the structure of its documents.

### Users
* **Purpose:** This collection contains the documents that represent the user information for their account. Each document represents a single user.
* **Document ID:** This is the uid generated automatically to represent this document.
* **Document structure:** Each document in the Users collection represents an individual user and contains fields that describe their profile and interactions in the app. A user document is structured as follows:

```
{
  "created_time": "October 24, 2024 at 2:59:45 PM UTC-4",  
  "display_name": "example name", 
  "email": "example@gmail.com",  
  "photo_url": "image path", 
  "recommendation_rating": 7,  
  "satisfaction_rating": 5, 
  "uid": "example UID" 
}

```

***

### goals
* **Purpose:** This collection contains documents that contains the properties of the goals created by the users.
* **Document ID:** This is the uid generated automatically to represent this document.
* **Document structure:** Each document in the goals collection represents an individual goal and contains fields that describe the goal's properties such as the type of goal. An example of the structure of a document in goals collection will be:

```
{
  "targetOutput": "Average",  
  "timeFrame": "Daily", 
  "progress": 40, 
  "goalType": "Carbon Footprint", 
  "user": "/users/User123",  
  "created": "October 24, 2024 at 2:59:45 PM UTC-4", 
  "deleted": false  
}
```

***

### items
* **Purpose:** This collection contains documents that store the relevant properties of items scanned by the users.
* **Document ID:** This is the uid generated automatically to represent this document.
* **Document structure:** Each document in the items collection represents an individual item and contains fields that describe the item's properties such as the barcode ID. An example of the structure of a document in items collection will be:

```
{
  "deleted": false, 
  "eco_grade": "A",  
  "ID": "1234567890",  
  "image": "https://example.com/images/item.jpg",  
  "item_name": "Organic Apple",  
  "nova": 1, 
  "nutrition": B,  
  "scanned_time": "October 24, 2024 at 2:59:45 PM UTC-4",  
  "user": "/users/User123" 
}
```

***

### Message
* **Purpose:** This collection contains document that have the relevant properties of the community post posted by users.
* **Document ID:** This is the uid generated automatically to represent this document.
* **Document structure:** Each document in the Message collection represents an individual community post. Each Message contains properties related to the community post such as the title and content of the post. An example of the structure of a document in items collection will be:

```
{
  "chat_count": 0,
  "content": "Reduce, reuse, and always recycle your waste, and buy products that are made from recycled materials",
  "image": "https://example.com/path/to/image.jpg",  
  "likes": 1,
  "post_time": "December 12, 2024 at 11:07:40 PM UTC-5",  
  "title": "Reduce, reuse, and always recycle your waste, and buy products that are made from recycled materials",
  "user": "/users/12345",  
  "views": 11
}
```

***

### post_interactions (Subcollection of Message collection)
* **Purpose:** This collection contains document that shows user's interaction with the post, such as like status, dislike status, and others.
* **Document ID:** This is the uid generated automatically to represent this document.
* **Document structure:** Each document in the post_interactions collection represents user's like status, dislike status, and when they have done this interaction to a post. An example of the structure of a document in items collection will be:

```
{
  "disliked": true,
  "interaction_time": "December 10, 2024 at 3:40:26 PM UTC-5",
  "liked": false,
  "user": "/users/123"
}
```

***

### actions
* **Purpose:** This collection contains documents that have the relevant properties of the actions users has done to reduce their environmental impact. 
* **Document ID:** This is the uid generated automatically to represent this document.
* **Document structure:** Each document in the actions collection represents an individual action. Each document contains properties related to the action the user has done to reduce their environmental impacts, such as the action and the date the action is done. An example of the structure of a document in items collection will be:

```
{
  "action": "Use Public Transportation",  
  "date": "December 8, 2024 at 12:00:00 AM UTC-5",
  "goal": "/goals/12345",  
  "progress": 8,  
  "user": "/users/67890" 
}
```

***

### comments
* **Purpose:** This collection contains documents that have the relevant properties of the comments users has posted to the post (Message document).
* **Document ID:** This is the uid generated automatically to represent this document.
* **Document structure:** Each document in the document collection represents an individual comments posted to post. It contains two sub collections: secondary_comments and commentInteractions. Each comment document contains properties such as posted time and content. An example of the structure of the documents in the collection will be:

```
{
  "content": "Hello!", 
  "post": "/Message/12345",  
  "time": "December 12, 2024 at 9:31:57 PM UTC-5",
  "user": "/users/67890" 
}
```

***

### secondary_comments (Subcollection of the comments collection)
* **Purpose:** This collection contains documents that have the relevant properties of the sub comments users has posted to the comment (comments document).
* **Document ID:** This is the uid generated automatically to represent this document.
* **Document structure:** Each document in the document collection represents an individual sub comment posted to a comment. Each comment document contains properties such as posted time and content. An example of the structure of the documents in the collection will be:

```
{
  "commentID": "/comments/123",
  "content": "hello",  
  "time": "December 9, 2024 at 8:59:15 AM UTC-5",  
  "user": "/users/123" 
}
```

***

### commentInteractions (Subcollection of the comments collection)
* **Purpose:** This collection contains documents that have the relevant properties of the user's interactions with the comment, such as like status to the comment (comments document).
* **Document ID:** This is the uid generated automatically to represent this document.
* **Document structure:** Each document in the document collection represents a user interaction with the comment (comments document). The properties of the document includes properties such as the user's like status to the comment. An example of the structure of the documents in the collection will be:
```
{
  "liked": true,  
  "time": "December 7, 2024 at 2:45:27 PM UTC-5", 
  "user": "/users/123"  
}
```

***

### favorites
* **Purpose:** This collection contains documents that represents the posts the user has favorited. 
* **Document ID:** This is the uid generated automatically to represent this document.
* **Document structure:** Each document in the document collection represents post a user has marked as favorite. It includes properties such as the user document reference and the post document reference. An example of the structure of the documents in the collection will be:
```
{
  "postID": "/Message/123",  
  "userID": "/users/123"  
}
```

***

### tipsAndTricks
* **Purpose:** This collection contains documents that represents tips to reduce environmental impacts.
* **Document ID:** This is the uid generated automatically to represent this document.
* **Document structure:** Each document in the document collection represents a tip for reducing user's environmental impacts. It is used to provide tips to the cloud function that retrieve information for tips. Each document contains properties of category and text (tip). An example of the structure of the document in this collection will be:
```
{
  "category": "Energy",
  "text": "Carpool with friends to school to save money and energy!"
}
```

***

## Fields and Data Types

### Users

* **Document fields details**
  * **created_time (timestamp):** Time the user registers the account.
  * **display_name (string):** Name of the user.
  * **email (string):** The email address of the user.
  * **photo_url (string):** The image path of the profile picture that user has uploaded.
  * **recommendation_rating (integer):** User rating on how likely they will recommend the app to their friend.
  * **satisfication_rating (integer):** User rating on the app.
  * **uid (string):** The user ID of the user account generated by Firestore.

***

### goals

* **Document fields details**
  * **created (timestamp):** the time this goal is created.
  * **deleted (boolean):** if the goal is deleted or not.
  * **goalType (string):** The type of user's goal, can be water or carbon.
  * **progress (integer):** user's progress on this goal.
  * **targetOutput (string):** How intense is the goal on reducing carbon footprint or water usage.
  * **timeFrame (string):** The timeframe of this goal, can be daily, weekly, and monthly.
  * **user (Doc Reference (users)):** This field points to the user document of the user that created this goal in the users collection.

***

### items

* **Document fields details**
  * **deleted (boolean):** if the item is deleted by the user.
  * **eco_grade (string):** the letter grade of the item's Ecoscore.
  * **ID (string):** The barcode ID of this item.
  * **image (string):** the path to the image that represents the scanned item.
  * **item_name (string):** the name of the item.
  * **nova (integer):** The NOVA score of the scanned item.
  * **nutrition (integer):** The nutrition score of the scanned item.
  * **scanned_time (timestamp):** the time the item was scanned by the user.
  * **user (Doc Reference (users)):** this field points to the user document of the user that created scanned this item in the users collection.

***

### Message

* **Document Fields Details:**
    * **chat_count (integer):** The number of comments or chats associated with this post.
    * **content (string):** The full content of the post. 
    * **image (string):** The URL or path to the image associated with the post. It could be an image that complements the content (e.g., "https://example.com/path/to/image.jpg").
    * **likes (integer):** The number of likes the post has received. 
    * **post_time (string):** The timestamp when the post was published.
    * **title (string):** The title of the post. This is the main heading or title associated with the content.
    * **user (Doc Reference (users)):** A document reference to the user who created the post. It links to a document in the Users collection. 
    * **views (integer):** The number of views the post has received. 

***

### post_interactions

* **Document Fields Details:**
    * **disliked (boolean):** User's dislike status to the post.
    * **interaction_time (timestamp):** The timestamp of when the interaction was made.
    * **liked (boolean):** User's like status to the post.
    * **user (Doc Reference (users)):** A document reference to the user who created the post. It links to a document in the Users collection. 

***

### actions

* **Document Fields Details:**
    * **action (string):** The action the user has completed.
    * **date (timestamp):** The timestamp of when the action was completed.
    * **goal (Doc Reference (goals)):** Document reference that points to the goal document that this action is accounted to.
    * **progress (integer):** Integer representing the progress added to the goal.
    * **user (Doc Reference (users)):** Document reference that points to the user document that the action belonged to.

***

### comments

* **Document Fields Details:**
    * **content (string):** String representing the content of the comment.
    * **post (Doc Reference (Message)):** Document reference that points to the Message document that this comment is posted in.
    * **time (timestamp):** Time the user posted the comment.
    * **liked (boolean):** If the comment is liked.
    * **likes (integer):** Amount of likes of this comment.

***

### secondary_comments

* **Document Fields Details:**
    * **commentID (Doc Reference (comments)):** Document reference pointing to the comment that this sub comment is posted to.
    * **content (string):** String representing the content of the comment.
    * **user (Doc Reference (users)):** Document reference that points to the user document that represent the user that posted this sub comment.
    * **time (timestamp):** Time the user posted the comment.

***

### commentInteractions 

* **Document Fields Details:**
    * **liked (boolean):** If the user has liked the comment.
    * **time (timestamp):** Time the user liked the comment.
    * **user (Doc Reference (users)):** Document reference that points to the user document that represent the user that liked the comment.

***

### favorites

* **Document Fields Details:**
    * **userID (Doc Reference (users)):** Document reference that points to the user document that represent the user that marked the post as favorite.
    * **postID (Doc Reference (Message)):** Document reference that points to the Message document that represent the post that the user that marked the post as favorite.

***

### tipsAndTricks

* **Document Fields Details:**
    * **Category (string):** Category of the tip.
    * **text (string):** Content of the tip.

***

### Relationship between each collections
* The `user` field of `items`, `Message`, `comments`, `secondary_comments`, `post_interactions`, `goals`, `actions`, `favorites`, `commentInteractions` collection documents are all a reference to the user documents. 

* The `goal` field in the documents within the actions collections is a reference to the document in goals collection. 

* The `postID` and `post` field in the `favorites` and `comments` documents are a reference to the Message collection document.

* The `commentID` field within the secondary_comments collection documents are a reference to the comments document.

* `secondary_comments` and `commentInteractions` are a subcollection of the comments collection.

* `post_interactions` collection is a subcollection of the Message collection.



## JSON Schema
This section displays the JSON schema of the documents within the Firestore following the 305Soft standard JSON schema format.

### Users:
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "User",
  "description": "Schema for user documents in Firestore",
  "type": "object",
  "properties": {
    "created_time": {
      "description": "The time when the user account was created",
      "type": "string",
      "format": "date-time"
    },
    "display_name": {
      "description": "The display name of the user",
      "type": "string"
    },
    "email": {
      "description": "The email address of the user",
      "type": "string",
      "format": "email"
    },
    "photo_url": {
      "description": "The URL of the user's profile photo",
      "type": "string",
      "format": "uri"
    },
    "recommendation_rating": {
      "description": "The rating given to the user for recommendations",
      "type": "integer",
      "minimum": 1,
      "maximum": 10
    },
    "satisfaction_rating": {
      "description": "The satisfaction rating for the user",
      "type": "integer",
      "minimum": 1,
      "maximum": 5
    },
    "uid": {
      "description": "The unique identifier of the user",
      "type": "string"
    }
  },
  "required": ["created_time", "display_name", "email", "uid"]
}
```

### goals:
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Goal",
  "description": "Schema for goal documents in Firestore",
  "type": "object",
  "properties": {
    "created": {
      "description": "The time when the goal was created",
      "type": "string",
      "format": "date-time"
    },
    "deleted": {
      "description": "A flag indicating if the goal is deleted",
      "type": "boolean"
    },
    "goalType": {
      "description": "The type of the goal (e.g., 'Carbon Footprint')",
      "type": "string"
    },
    "progress": {
      "description": "The current progress of the goal, typically a percentage",
      "type": "integer",
      "minimum": 0
    },
    "targetOutput": {
      "description": "The expected outcome or target for the goal",
      "type": "string"
    },
    "timeFrame": {
      "description": "The timeframe for achieving the goal (e.g., 'Monthly')",
      "type": "string"
    },
    "user": {
      "description": "A reference to the user document who owns the goal",
      "type": "string",
      "pattern": "^/users/.+$"
    }
  },
  "required": ["created", "deleted", "goalType", "progress", "targetOutput", "timeFrame", "user"]
}
```

### items:
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Item",
  "description": "Schema for item documents in Firestore",
  "type": "object",
  "properties": {
    "deleted": {
      "description": "A flag indicating if the item is deleted",
      "type": "boolean"
    },
    "eco_grade": {
      "description": "The eco-friendliness grade of the item (e.g., 'a', 'b')",
      "type": "string",
      "enum": ["a", "b", "c", "d", "e"]
    },
    "image": {
      "description": "The URL to the image of the item",
      "type": "string",
      "format": "uri"
    },
    "item_name": {
      "description": "The name of the item",
      "type": "string"
    },
    "nova": {
      "description": "The NOVA classification for the item (e.g., 1, 2, 3)",
      "type": "integer",
      "enum": [1, 2, 3, 4]
    },
    "nutrition": {
      "description": "The nutrition grade of the item (e.g., 'a', 'b')",
      "type": "string",
      "enum": ["a", "b", "c", "d", "e"]
    },
    "scanned_time": {
      "description": "The timestamp when the item was scanned",
      "type": "date-time",
      "format": "date-time"
    },
    "user": {
      "description": "A reference to the user document who owns the item",
      "type": "string",
      "pattern": "^/users/.+$"
    }
  },
  "required": ["deleted", "eco_grade", "image", "item_name", "nova", "nutrition", "scanned_time", "user"]
}
```

### Message:
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "chat_count": {
      "type": "integer",
      "description": "The number of chat messages related to the post"
    },
    "content": {
      "type": "string",
      "description": "Content of the post"
    },
    "image": {
      "type": "string",
      "description": "URL of the image associated with the post"
    },
    "likes": {
      "type": "integer",
      "description": "The number of likes the post has received"
    },
    "post_time": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp when the post was created"
    },
    "title": {
      "type": "string",
      "description": "Title of the post"
    },
    "user": {
      "type": "string",
      "description": "Reference to the user document"
    },
    "views": {
      "type": "integer",
      "description": "Number of views the post has received"
    }
  },
  "required": [
    "chat_count",
    "content",
    "image",
    "likes",
    "post_time",
    "title",
    "user",
    "views"
  ]
}
```

### post_interactions
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "disliked": {
      "type": "boolean",
      "description": "Indicates whether the post was disliked"
    },
    "interaction_time": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp when the user interacted with the post"
    },
    "liked": {
      "type": "boolean",
      "description": "Indicates whether the post was liked"
    },
    "user": {
      "type": "string",
      "description": "Reference to the user document"
    }
  },
  "required": [
    "disliked",
    "interaction_time",
    "liked",
    "user"
  ]
}
```

### actions
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "action": {
      "type": "string",
      "description": "Description of the action to be taken"
    },
    "date": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp when the action was recorded"
    },
    "goal": {
      "type": "string",
      "description": "Reference to the goal document"
    },
    "progress": {
      "type": "integer",
      "description": "The progress made towards the goal"
    },
    "user": {
      "type": "string",
      "description": "Reference to the user document"
    }
  },
  "required": [
    "action",
    "date",
    "goal",
    "progress",
    "user"
  ]
}
```

### comments
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "content": {
      "type": "string",
      "description": "The content of the comment"
    },
    "likes": {
      "type": "integer",
      "description": "Number of likes the comment has received"
    },
    "post": {
      "type": "string",
      "description": "Reference to the related post (Message) document"
    },
    "time": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp when the comment was created"
    },
    "user": {
      "type": "string",
      "description": "Reference to the user who made the comment"
    }
  },
  "required": ["content", "likes", "post", "time", "user"]
}
```

### secondary_comments
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "commentID": {
      "type": "string",
      "description": "Reference to the parent comment"
    },
    "content": {
      "type": "string",
      "description": "The content of the secondary comment"
    },
    "time": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp when the secondary comment was created"
    },
    "user": {
      "type": "string",
      "description": "Reference to the user who made the secondary comment"
    }
  },
  "required": ["commentID", "content", "time", "user"]
}
```

### commentInteractions
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "liked": {
      "type": "boolean"
    },
    "time": {
      "type": "string",
      "format": "date-time",
      "description": "The timestamp when the record was created, in ISO 8601 format (UTC)."
    },
    "user": {
      "type": "string",
      "description": "A reference to the user document in Firestore, identified by the document path."
    }
  },
  "required": ["liked", "time", "user"],
  "additionalProperties": false
}
```

### favorites
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "postID": {
      "type": "string",
      "description": "Reference to the post (Message) that is favorited"
    },
    "userID": {
      "type": "string",
      "description": "Reference to the user who favorited the post"
    }
  },
  "required": ["postID", "userID"]
}
```

### tipsAndTricks
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "category": {
      "type": "string",
      "description": "Category of the tip (e.g., 'Energy')"
    },
    "text": {
      "type": "string",
      "description": "The tip or trick description"
    }
  },
  "required": ["category", "text"]
}
```
