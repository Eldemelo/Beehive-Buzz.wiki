# A. Overview
* Project name: Beehive Buzz
* Purpose: Fostering, supporting and building local communities. 
* Brief description: Beehive Buzz is a social media app and event hub focused on creating, boosting and supporting local communities. Shows posts from limited ranges to show users what is happening near them. 
* Main features: A main feed featuring posts with likes and comments, an events page for posting and sharing events, and customizable profile page.
* Technologies used: Dart/Flutter, FlutterFlow, Firestore, Firebase, Geotagging API calls

# B. Architecture 
* Purpose: Our app features various custom FlutterFlow components for User Posts, User Comments, Event Posts, as well as the various dropdown menus and post creation pages. 
* Architecture Diagram: 
  * Post: 
![image](https://github.com/user-attachments/assets/2b82b1b0-4ef9-4ea4-bd7c-8a83ad20eb73)

  * Event: 
![image](https://github.com/user-attachments/assets/e371335b-a830-4a6b-a880-b40bc3ec16d6)

  * Filter Dropdown: 
![image](https://github.com/user-attachments/assets/852f901a-4a3f-49c9-82fa-d600ea05eb3c)

  * User Comments: 
![image](https://github.com/user-attachments/assets/f41d6804-5f66-4193-97b1-669c8f6c8a8d)

  * Delete Post Dropdown: 
![image](https://github.com/user-attachments/assets/6d08c20b-ec2e-4827-8ab0-c3694a32c90c)

* Frontend Architecture: The frontend arcitecture is all made in FlutterFlow. There are Custom FlutterFlow Components for User Posts, User Comments, Event Posts, Filter Dropdown, Delete Post Dropdown, and New Comments, all of which pop up on their respective pages when their respective buttons are clicked.
* Backend Architecture: Our backend is hosted in Google's Firebase Console. This includes a Firestore Database which all User Documents, Post Documents, and Event Documents are written to and read from. These are accessible by FlutterFlow and allow our app to store lots of data. 

# C. UX Flow
* Purpose: Navigation throughout the app is meant to be a user friendly expirience that is easily understandable. The login page has two tabs, a Sign Up tab and a Login tab. The sign up tab (once filled in with new credentials) leads to the onboarding page where users are prompted to fill in information about themselves that will appear on their profile (this can be changed at any time). After this, they are redirected to the main homepage. The Login button also redirects to the main homepage when filled in with the correct credentials. At the bottom of the homepage is a hotbar featuring: Home, the main feed tab, Events, the events post feed, Profile, which shows the user's profile including posts they've made and posts they've liked, and Settings. This hotbar can be navigated from just about any screen of the app. When buttons such as New Post or New Event are selected, a new post style page appears which users can edit and then post, redirecting them to the feed they posted to.  
* Wireframes: 
![image](https://github.com/user-attachments/assets/716841b2-6b8b-48b0-bea8-4d7250b72210)

* App Screen Flow: 
![image](https://github.com/user-attachments/assets/9409cdb7-8650-40e9-b3b4-306abe063470)

# D. Database Schema 
* Purpose: Our Firebase has multiple collections for storing the various documents we reference throughout our project. The collections are shown below.
* Database Diagram: 
  * Users: 
![image](https://github.com/user-attachments/assets/324ac1f8-e38d-4f7c-9154-b68ac8b77659)
  * Users Posts: 
![image](https://github.com/user-attachments/assets/185ea355-4454-4896-ba9a-47703442dcb2)
  * Users Posts -> Comments:
![image](https://github.com/user-attachments/assets/c24c7116-03ba-43df-b338-648f6bf017b5)
  * Events:
![image](https://github.com/user-attachments/assets/8fdaf440-8c72-4ecc-9d60-749065ee3e73)
* Collections and Documents: The Users document collection contains all of the information about our applicaiton's users. The posts, comments, and events collection all store the relavant data to geotag the post and display its contents to users. The specific fields and their types are shown below.  
* Fields and Data Types: 
  * Users:
    * email (String): the email users sign up with. This is unique to the user.
    * display_name (String): the user's display name as it appears on their profile page and posts. 
    * photo_url (Image Path): the url for their profile photo that appears on their posts and profile page.
    * uid (String): their unique user id, which is referenced in firebase.
    * created_time (DateTime): the local time when they created their account.
    * phone_number (String): the user's phone number for potential verification purposes (not currently used).
    * birth_date (DateTime): the user's birthday, as it appears on their profile page and for age verification purposes.
    * hometown (String): their hometown, which appears on their profile page.
    * bio (String): their profile's bio information.
    * username (String): a unique username starting with an @
    * liked_posts (List<Doc Reference (users_posts)>): a list of posts liked by the user, so that they can be displayed on their profile page.
    * comments (List<Doc Reference (comments)>): a list of the user's comments on posts.
    * interested_events (List<Doc Reference (events)>): a list of events the user is currently registered for.
    * prev_username (String): the user's previous username which is saved in case the one they are trying to switch it to becomes taken.
  * User Posts:
    * many of the fields are the same as in the Users collection and are sourced directly from the Authenticated User Reference. These fields are:
      * uid (String), display_name (String), username (String), email (String), and display_photo_url (Image Path).
    * post_body (String): the body of the post.
    * post_media (DateTime): the time the post was made, used for filtering.
    * contains_media (Boolean): whether or not the post contains a media file.
    * media_url (String): the url of whatever media is contained within the post.
    * postUser (Doc Reference(users)): reference to the document of the user who made the post, used to get any fields that are the same as in users collection.
    * comments (List <Doc Reference (comments>): a list of the post's comments.
    * postCoords (LatLng): the coordinates at which the post was created from, used for filtering.
    * postCity (String): the city the post was made from, displayed on the post
    * postState (String): the state the post was made from, displayed on the post alongside postCity.
    * postLat / postLong (Doubles): the posts respective latitude and longitude, saved for filtering purposes. 
    * userLikes (List<Doc Reference(users)>): list of users who have liked a specific post.
    * photo_url (ImagePath): the url for any photo media that has been added to a post.
  * Comments (sub-collection of user_posts):
    * body (String): the body of the comment.
    * comment_user (Doc Reference(users)): reference to the document of the user who posted the comment.
    * comment_likes (List<Doc Reference(users)>): the list of users who have liked the comment.
    * comment_time (DateTime): the time the comment was posted, for ordering purposes.
    * comment_city (String): the city the comment was posted from, displayed on the comment.
    * comment_state (String): the state the comment was posted from, displayed on the comment alongside comment_city).
  * Events:
    * overlapping fields from Users (same as with posts collection):
      * uid (String), display_name (String), username (String), and displayPhotoURL (Image Path)
    * event_name (String): the name of the event, displayed in the post.
    * event_description (String): the description of the event, displayed in the post.
    * event_location (String): the location of the event, displayed in the post.
    * created_time (DateTime): the time the event was created, for filtering purposes.
    * event_time (DateTime): the time the event is occuring, displayed in the post.
    * eventUser (Doc Reference (users)): reference to the document of the user who made the event. 
    * num_interested (Integer): the number of interested users, formerly displayed in the opost (outdated).
    * event_lat / event_long (String): the latitude and longitude of the location of the event, used for geotagging purposes, saved from an address reverse search API call.
    * event_street (String): the street the event is taking place, which is fed into the API call to reverse search the coordinates.
    * event_town (String): the town or city the event is taking place, which is fed into the API call to reverse search the coordinates.
    * event_state (String): the state the event is taking place, which is fed into the API call to reverse search the coordinates.
    * event_country (String): the country the event is taking place, which is fed into the API call to reverse search the coordinates.
    * event_postalcode (String): the postal code of the address the event is taking place, which is fed into the API call to reverse search the coordinates.
    * interestedUsers (List<Doc Reference(users)>): the list of interested users, used to calculate the number of interested users. 
* JSON Schema: `{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "users": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "bio": { "type": "string" },
          "birth_date": { "type": "string", "format": "date-time" },
          "created_time": { "type": "string", "format": "date-time" },
          "display_name": { "type": "string" },
          "email": { "type": "string", "format": "email" },
          "hometown": { "type": "string" },
          "interested_events": {
            "type": "array",
            "items": { "type": "string", "pattern": "^/events/[A-Za-z0-9]+$" }
          },
          "liked_posts": {
            "type": "array",
            "items": { "type": "string", "pattern": "^/user_posts/[A-Za-z0-9]+$" }
          },
          "photo_url": { "type": "string", "format": "uri" },
          "uid": { "type": "string" },
          "username": { "type": "string" }
        },
        "required": [
          "bio",
          "birth_date",
          "created_time",
          "display_name",
          "email",
          "hometown",
          "interested_events",
          "liked_posts",
          "photo_url",
          "uid",
          "username"
        ]
      }
    },
    "posts": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "display_name": { "type": "string" },
          "display_photo_url": { "type": "string", "format": "uri" },
          "like_users": {
            "type": "array",
            "items": { "type": "string", "pattern": "^/users/[A-Za-z0-9]+$" }
          },
          "likes": { "type": "integer", "minimum": 0 },
          "postCity": { "type": "string" },
          "postCoords": {
            "type": "object",
            "properties": {
              "latitude": { "type": "number", "minimum": -90, "maximum": 90 },
              "longitude": { "type": "number", "minimum": -180, "maximum": 180 }
            },
            "required": ["latitude", "longitude"]
          },
          "postLat": { "type": "number", "minimum": -90, "maximum": 90 },
          "postLong": { "type": "number", "minimum": -180, "maximum": 180 },
          "postState": { "type": "string" },
          "postUser": { "type": "string", "pattern": "^/users/[A-Za-z0-9]+$" },
          "post_body": { "type": "string" },
          "post_time": { "type": "string", "format": "date-time" }
        },
        "required": [
          "display_name",
          "display_photo_url",
          "like_users",
          "likes",
          "postCity",
          "postCoords",
          "postLat",
          "postLong",
          "postState",
          "postUser",
          "post_body",
          "post_time"
        ]
      }
    },
    "events": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "created_time": { "type": "string", "format": "date-time" },
          "displayPhotoURL": { "type": "string", "format": "uri" },
          "display_name": { "type": "string" },
          "eventUser": { "type": "string", "pattern": "^/users/[A-Za-z0-9]+$" },
          "event_description": { "type": "string" },
          "event_lat": { "type": "string", "pattern": "^-?\\d+(\\.\\d+)?$" },
          "event_long": { "type": "string", "pattern": "^-?\\d+(\\.\\d+)?$" },
          "event_location": { "type": "string" },
          "event_name": { "type": "string" },
          "event_postalcode": { "type": "string" },
          "event_state": { "type": "string" },
          "event_street": { "type": "string" },
          "event_time": { "type": "string", "format": "date-time" },
          "event_town": { "type": "string" },
          "interestedUsers": {
            "type": "array",
            "items": { "type": "string", "pattern": "^/users/[A-Za-z0-9]+$" }
          },
          "num_interested": { "type": "integer", "minimum": 0 },
          "username": { "type": "string" }
        },
        "required": [
          "created_time",
          "displayPhotoURL",
          "display_name",
          "eventUser",
          "event_description",
          "event_lat",
          "event_long",
          "event_location",
          "event_name",
          "event_postalcode",
          "event_state",
          "event_street",
          "event_time",
          "event_town",
          "interestedUsers",
          "num_interested",
          "username"
        ]
      }
    }
  },
  "required": ["users", "posts", "events"]
}`

# E. Metrics
* Metrics description: 
![image](https://github.com/user-attachments/assets/296d0ebb-59a0-4692-abff-228b95fe47f8)

* Metrics collection (formerly METRICS.md): 
![image](https://github.com/user-attachments/assets/0369f621-981f-46b7-88d7-740545c8b6a8)

# F. API Documentation
* Purpose: Beehive Buzz utilizes two similar API calls to aid in the geotagging process. These API calls are getCityState and reverseSearchCityState. GetCityState takes the current coordinates the user is at and returns the city/town and state they are in to be displayed on their posts. ReverseSearchCityState does the opposite, taking the address of the event a user has created and getting its coordinates. 
* API Endpoints: 
  * getCityState: https://geocode.maps.co/reverse
  * reverseSearchCityState: https://geocode.maps.co/search
* Request and Response Formats: 
  * getCityState: 
    * Headers: None
    * Parameters: lat and lon, from variables latitude and longitude (doubles), taken from the user's location
    * JSON Path:
![image](https://github.com/user-attachments/assets/7fdecbcb-fa2c-4e91-b4b2-a93d80b86816)
  * reverseSearchCityState:
    * Headers: None
    * Parameters: street, city, state, country, postal code (strings), taken from what the user entered into their event details.
    * JSON Path: 
![image](https://github.com/user-attachments/assets/a218e8f8-bff4-4455-a615-ae2aa62ef5a7)
* Authentication: Both APIs require a key, which are in the FlutterFlow.

# G. Backend Services (INCOMPLETE)
* Purpose: Beehive Buzz uses Google Firebase for its authentication and Google Firestore for its data storage. These services enable us to have full user authentication and store a decent amount of data completely free of charge. 
* Authentication: Google Firebase allows for simple email/password authentication. This is currently the only way to sign in, although we may add a sign in with Google option in the future. 
* Cloud Functions:  Our application does not use any Cloud Functions.
* Database Security: Our Firestore Database's Security Rules are deployed directly from FlutterFlow.
![image](https://github.com/user-attachments/assets/c9bd0fd4-2b01-4095-a3ff-e4b6b626327f)

* Metrics/Analytics:  Our metrics and analytics are collected by Firebase, in the Firebase Analytics tab. A lot of information is collected here automatically while our app is in use. 
![image](https://github.com/user-attachments/assets/3b57d7e6-0c6e-444d-84a1-28e29978a4fe)

* Remote Configuration: Beehive Buzz does not utilize Remote COnfiguration.