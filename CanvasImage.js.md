## CanvasImage.js

A simple wrapper over Image component from konva. It is used to display all the images in the game such as pieces and board.
We have added a ref to the actual konva image component so that we can get a handle of the image and could manipulate it directly from board.js

### Note
In our logic we allow **Board** component as well as all **CanvasImage** components to render just once after user loads a new game. After that we don't allow the render function in **Board** to be called. We always get the handle of the konva image from this component and manipulate it directly from **Board** component. For more details see documentation of [Board](https://github.com/yoav-zibin/GamePortalReact/wiki/Board.js) component.