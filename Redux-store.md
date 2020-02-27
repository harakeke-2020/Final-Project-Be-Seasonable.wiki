Redux store initial state

```
{
  foodList,
  error,
  pending
}
```

Redux actions exist for:

- error (error.js)
- getInSeasonFoodsAction (getInSeasonFoodsAction.js)

These include the following constants:

- GET_IN_SEASON_FOODS_PENDING
- GET_IN_SEASON_FOODS_SUCCESS
- ERROR

Redux reducers

There is a combinedReducer at index.js in the Reducer folder

- error (error.js)
- getInSeasonFoodReducer (getInSeasonFoodReducer.js)
- pending (pending.js)