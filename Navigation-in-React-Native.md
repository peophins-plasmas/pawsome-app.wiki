All navigation components were from React Navigation [React Navigation docs](https://reactnavigation.org/)

In App.js, the main navigator that is used is <MyDrawer/>, defined from lines 201-246. The Drawer navigator renders three screens, each of which are a Stack Navigator for their respective categories of screens. 

HomeStack  is defined from lines 154-178 and renders the BottomNav (defined in BottomNav.js) and the single PetScreen

BottomNav.js is a bottom tab navigator that renders the HomeScreen  which displays "My Pets" and a future "Pets I Sit" page

CalendarStack is defined from lines 180-199 and renders the CalendarScreen aka "tasks"

UserProfileStack is defined lines 129-152 and renders the UserScreen and single PetScreen 

[Drawer Navigation Docs](https://reactnavigation.org/docs/drawer-navigator/#screenoptions)

[Article on Combining Navigators](https://www.blog.ezekielekunola.com/combining-stack-tab-and-drawer-navigations-in-react-native-with-react-navigation-5)

[Another article that shows multiple navigators](https://medium.com/@jacrplante/react-native-screens-multiple-stacks-da112a94ad24)



