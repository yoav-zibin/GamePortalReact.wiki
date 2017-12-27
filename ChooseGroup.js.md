## ChooseGroup.js
![](https://github.com/yoav-zibin/GamePortalReact/blob/wiki-res/images/screen-2.png)
- This component is just a container for smaller components such as CreateGroup, RecentlyConnected and MyGroups
- We have added media queries to this component and it should look good on all screen sizes.
- Various child components pass information among each other using this component. eg: CreateGroup component triggers event to create a group and passes the name of the group to RecentlyConnected component, which finally selects group participants and create the group. 