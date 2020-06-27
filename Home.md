# SECTION 8: TIME TO PRACTICE - THE SHOP APP

## 160. Planning the App
![wire frame](https://i.imgur.com/IjMraBI.png)


## 161. Creating the Basic Project Setup
### Creating a new app
```
$ expo init rn-topshop-app
$ cd rn-testy-recipes
$ npm start
```


### Installing dependencies
```
$ npm install redux react-redux
$ npm install react-navigation react-navigation-header-buttons

$ expo install react-native-gesture-handler
$ expo install react-native-reanimated
```


### Creating files & folders
* components
* constants
* navigations
* screens
  * shop
    * CartScreen.js
    * OrdersScreen.js
    * ProductDetailScreen.js
    * ProductsOverviewScreen.js
  * user
    * EditProductScreen.js
    * UserProductsScreen.js
* store
  * actions
  * reducers