## firebase.js
- All the utility functions that are needed to access firebase are defined in this file.
- Functions for following important functionalities are defined in this file:
    - Logic to initialize push notification by requesting notification permission, generating fcm token and then saving this fcm token in firebase realtime database. It also adds a listener for in-app notifications.
    - It contains the logic to add a new user to firebase realtime database at `/users` path.
    - It contains methods which adds listeners for presence system. Presence system is the one which manages online/offline status of all the users.
    - It also contains methods which adds current user's id to recently connected in firebase at `/gamePortal/recentlyConnected` path automatically once the user logs in.