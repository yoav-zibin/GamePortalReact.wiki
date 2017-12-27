## Chat.js
![](https://github.com/yoav-zibin/GamePortalReact/blob/wiki-res/images/screen-4.png)
- This component displays UI for chat.
- It adds listener at the following firebase path and displays new messages whenever new message is added in firebase:  
`gamePortal/groups/$groupId/messages`
- It also listens to signals for video call at following firebase path and starts a video call as soon as a signal is added in firebase:  
`users/$userId/privateButAddable/signal`
- Instead of displaying timestamp when message was sent/received, we display **timeAgo**, ie: how many second/minutes/hours ago this message was sent/received.
- It also has functionality to scroll to bottom when **Chat** component is mounted or whenever new message is sent/received.