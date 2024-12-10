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

# D. Database Schema (INCOMPLETE)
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
* JSON Schema: 305Soft standard JSON schema (MISSING!!!)

# E. Metrics (INCOMPLETE)
* Metrics description - HEART framework
* Metrics collection (formerly METRICS.md)

# F. API Documentation (INCOMPLETE)
* Purpose: Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats.
* API Endpoints: List of API endpoints with descriptions of their purpose.
* Request and Response Formats: Details of the expected request and response formats, including headers, parameters, and body content. If JSON is used, then provide the JSON schema.
* Authentication: Description of any authentication mechanisms used (e.g. API keys and how they are managed).

# G. Backend Services (INCOMPLETE)
* Purpose: Detail the configuration and usage of various services integrated into the app.
* Authentication: Configuration and usage of Authentication, including the authentication method(s) used (e.g. email/password, Google, Facebook, etc) any custom rules or integrations
* Cloud Functions:  Overview of Cloud Functions used, their triggers, code, code documentation, and deployment
* Database Security: Describe database security rules and how/where they are set.
* Metrics/Analytics:  Describe how all metrics are collected referring to specific services on the backend (e.g. Firebase Analytics).
* Remote Configuration: If Remote Configuration is used with your app, then describe the configurations controlled by it and the typical instances in which a component would be updated.