# Component Architecture for MVP

```
<App/>
   - <Header />     '/'
   - <Waiting />    '/'
   - <FoodList />   '/'
      - <FoodItem />
   - <Footer />     '/'
```

# Component Architecture for Stretch

```
<App/>
   - <Header />     '/'
      - <Nav />
   - <Waiting />    '/'
   - <Error />    '/'
   <Switch>
    - <FoodList />   '/'
       - <FoodItem /> 
    - <FoodDetails />   '/:id'
   <Switch />
   - <Footer />     '/'

```

## FoodList and FoodItem components

#### Location: `/client/components/FoodList.jsx` and `/client/components/FoodItem.jsx`  

FoodList is an async component that use the getInSeasonFoods async action to call the redux store and make an api call to get the foods for this month. It passes that to a child component, FoodItem, which maps through returned foods and creates a list.

## Waiting Component 

#### Location: `/client/components/Waiting.jsx` 

Async component that uses redux store `waiting` state to display a waiting indicator gif/svg while waiting for front end components to render. Tests in `Waiting.tests.js`, uses Jest-DOM & react testing-library.  

## Error Component

#### Location: `/client/components/Error.jsx`

The Error Component displays its message prop to the user if the error isn't false. The prop comes from the Redux's stores error property and therefore is a connected component. Tests are located in `Error.test.jsx` and each test uses Jest-DOM & react testing-library. 

## About Component

#### Location: `/client/components/About.jsx`

This component is visible on the /about route.

This contains simple information about what our project is and how it works.

## Menu component

#### Location: `/client/components/Menu.jsx`

This component is visible on all routes. It has links to home and the about page. The home page link uses the redux store to ensure state is set back to current month when home is clicked.

## FoodDetail component

#### Location: `/client/components/FoodDetail.jsx`

This component is only visible on the $apiUrl/:id  route. It shows detail for the selected food (average price, flags on ethical/enviro issues etc).  