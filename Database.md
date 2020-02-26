NB: ERD IMAGE HERE

## Database Functions

Locations: `PATH`

`getInSeasonFoods(month)`  

RETURNS Array of food Objects for a given month. Price is the mean of previous years for the selected month.

```js
{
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

RETURNS: food object for selected food and month

```js
{
  id: 1
  name: Apple
  price: 1.25
  image: '/path'
}
```
