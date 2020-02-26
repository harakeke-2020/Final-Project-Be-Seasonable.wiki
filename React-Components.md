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