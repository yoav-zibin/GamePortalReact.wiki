## MyGroups.js

- This component reads all the groups joined by the user and displays them. It reads this information from following firebase path:  
`users/$userId/privateButAddable/groups`
- We use tooltip to display names of all the group participants on mouse hover.
- For safety we have added a null check, if a group, which user was member of previously, doesn't exist anymore.