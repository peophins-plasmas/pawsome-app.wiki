# Nested Navigators

All navigation components were from React Navigation [React Navigation docs](https://reactnavigation.org/)

In App.js, the main navigator that is used is <MyDrawer/>, defined from lines 201-246. The Drawer navigator renders three screens, each of which are a Stack Navigator for their respective categories of screens. 

HomeStack  is defined from lines 154-178 and renders the BottomNav (defined in BottomNav.js) and the single PetScreen

BottomNav.js is a bottom tab navigator that renders the HomeScreen  which displays "My Pets" and a future "Pets I Sit" page

CalendarStack is defined from lines 180-199 and renders the CalendarScreen aka "tasks"

UserProfileStack is defined lines 129-152 and renders the UserScreen and single PetScreen 

[Drawer Navigation Docs](https://reactnavigation.org/docs/drawer-navigator/#screenoptions)

[Article on Combining Navigators](https://www.blog.ezekielekunola.com/combining-stack-tab-and-drawer-navigations-in-react-native-with-react-navigation-5)

[Another article that shows multiple navigators](https://medium.com/@jacrplante/react-native-screens-multiple-stacks-da112a94ad24)

# Custom Drawer Toggle Hamburger Menu

The custom menu icon is imported from [Expo Ionicons](https://docs.expo.io/guides/icons/) and utilizes the custom options on each screen in each Stack (HomeStack, CalendarStack, UserProfileStack). Navigation of the drawer is passed down through props and implemented in the onPress of the menu icon. 

`headerLeft: () => <Ionicons name="ios-menu" size={32}
                                      color={colors.yellow}
                                      onPress={() => navigation.toggleDrawer()}/>`

# Custom Back Icon

The custom back icon is only rendered on the single Pet Screen in both the UserProfileStack and the HomeStack and is made possible with the custom options (headerBackImage)

`headerBackImage: () => (<Ionicons name={"ios-arrow-back"} size={32}
          color={colors.yellow}/>)`

# Custom Drawer Content

The logout functionality is also in the drawer and is defined from lines 85-117. It is passed into the Drawer Navigator is drawerContent

Line 208
`drawerContent={(props) => <CustomDrawerContent {...props} />}`

# Logo Navigation to My Pets

The custom header image on each Stack Screen navigates to the My Pets page onPress through navigation, passed down in props

Lines 119-127
`function LogoTitle(props) {
    return (
      <Image
        style={{ width: 200, height: 40, resizeMode: "contain" }}
        source={require("./assets/pawsome_logo.png")}
        onPress={() => props.navigation.jumpTo('My Pets')}
      />
    );
  }`

