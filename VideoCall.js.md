## VideoCall.js
![](https://github.com/yoav-zibin/GamePortalReact/blob/wiki-res/images/video-call.png)
- We use webRTC to allow video call between two users.
- In future this component should allow video call between any number of users.
- We use following path of firebase realtime database for signaling to initiate a video call:  
`users/$targetUserId/privateButAddable/signal`
- To successfully initiate a video call both the users should be online and should be in same game room.
- We wait for 15 seconds after initiating a call. If the call is not setup within 15 seconds we quit the call and the user should try again after some time.
- In current implementation we haven't added functionality to allow user on the receiving end to hang up call without answering. This feature should definitely be added in future.
- To understand webRTC please follow this [example](https://github.com/yoav-zibin/FirebaseExample/blob/gh-pages/src/firebaseWebRTC.ts) and demo is available [here](https://yoav-zibin.github.io/FirebaseExample/firebaseWebRTC).