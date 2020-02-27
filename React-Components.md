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

## Waiting Component 

#### Location: `/client/components/Waiting.jsx` 

Async component that uses redux store `waiting` state to display a waiting indicator gif/svg while waiting for front end components to render. Tests in `Waiting.tests.js`, uses Jest-DOM & react testing-library.  
