## Play.js

![](https://github.com/yoav-zibin/GamePortalReact/blob/wiki-res/images/screen-3.png)

- This component is just a container which holds various components.
- The url of this component is `/play/$groupId`
- Based on the state it displays appropriate component on the right side. It chooses among following components:  
    - Chat
    - VideoCall
    - GameSelector
    - ShowGroupMembers
    - RecentlyConnected
- All the child components such as GameSelector, VideoCall etc uses this component to pass the information among each other. eg: GameSelector passes the selected spec information to PlayArena component via Play component.