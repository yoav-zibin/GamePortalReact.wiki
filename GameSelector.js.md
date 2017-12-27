## GameSelector.js
![](https://github.com/yoav-zibin/GamePortalReact/blob/wiki-res/images/screen-5.png)
- A quite simple component which reads all the specs from following firebase path and displays all available spec names as a drop down list.  
`/gameBuilder/gameSpecs`
- It also reads all the specs from following path and displays those spec names in recently played games.  
`/gamePortal/groups/$groupId/matches`
- Once user selects a spec and click on *Start New Game/Continue Game* this component loads that spec and displays the game.