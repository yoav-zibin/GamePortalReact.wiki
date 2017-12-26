## Login.js

- When the user has not logged in, this page allows user to login using various options. These options include, signin with google, facebook, github, twitter. It also allows previously registered users to signin using email-id and password.

- If user chooses to login with any social login provider eg: facebook, it will fetch user's facebook id and save it in firebase at following path:  
`/users/$userID/privateFields/facebookId`
- We also fetch user's facebook friends who are using our app. After fetching the friend list we convert those facebook user-ids to our firebase user-ids and save at following path:  
`/users/$userID/privateFields/friends`  

#### Note
Getting friends functionality is currently implementer only for facebook and is missing for other social authentication providers (twitter, google, github).
