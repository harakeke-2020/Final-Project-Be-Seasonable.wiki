NB: ERD IMAGE HERE

## Database Functions

Locations: `PATH`

`getInSeasonFoods(month)`
RETURNS Array of food Objects for a given month. Price is the mean of previous years for the selected month.
```{
  [
    {
      id: 1
      name: 'Apple'
      price: 1.25
      image: '/path'
    },
    {
      id:
      name:
      price:
      image: '/path'
    }
  ]
}
```

`getFoodDetails`
```
{
  id: 1
  name: Apple
  price: 1.25
  image: '/path'
}
```
