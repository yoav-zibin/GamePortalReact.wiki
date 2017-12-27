## RecentlyConnected.js
- It reads all the users from following firebase path and displays their names:  
`/gamePortal/recentlyConnected`
- It contains slightly complicated logic to show online/offline status of recently connected users with the help of green/red dots.
- Whenever status of any user gets changed (online/offline) the color of the dot changes appropriately.
- We have also handled the case when user is online from two different machines and gets offline from one of them. All that logic is present in `componentWillMount` function.
- It is very important to turn off firebase db refs in `componentWillUnmount` function.
- We use this same component at three different places.
    1. To show recently Connected users.
    2. To show facebook friends. 
    3. Same component is used when user wants to add more members to already created group.
- This component also contains logic to create a new group and add members to already created group.