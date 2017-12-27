## Board.js

- Board Component is the child component of [PlayArena](https://github.com/yoav-zibin/GamePortalReact/wiki/PlayArena.js) component and is responsible of displaying all the graphics of the game where users can interact with the game.
- We use [konva](https://konvajs.github.io/) library to render game graphics.
- We only render **Board** component when a new game is loaded. To prevent this component from rendering we use react api `shouldComponentUpdate()`. We handle all movement of game pieces or animations through javascript. 
- As this component is rendered only once at the time when a new game is loaded, thats why we moved all the logic to display card visibility information to the **PlayArena** component.
- In current implementation this component can handle following types of game pieces:  
    - standard
    - toggable
    - pieces with rotatable degrees
    - dice
    - card
    - cardsDeck
- Logic for following card types will be implemented in future updates:
    - piecesDeck
    - drawable