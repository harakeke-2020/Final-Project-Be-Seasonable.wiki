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
