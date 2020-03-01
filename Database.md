![](https://raw.githubusercontent.com/harakeke-2020/Final-Project-Be-Seasonable/master/ERD.png)

## Database Functions

Locations: `PATH`

`getInSeasonFoods(month)`  

RETURNS Array of food Objects for a given month. Price is the mean of previous years for the selected month.

```js
  [
    {
      id: 2,
      name: 'Avocados',
      reoName: 'Awakato',
      month: 2,
      price: 8.26
      image: '/path',
      nzGrown: true,
      lastMonth: 7,
      firstMonth: 3
      details: ' Are good. '
      

    },
    {
      id: 3,
      name: 'Bananas',
      reoName: 'Panana',
      month: 2,
      price: 2.81,
      image: '/path',
      nzGrown: true,
      lastMonth: 9,
      firstMonth: 4,
      details: ' Yummy '
    }
  ]
```

`getFoodDetails`  

RETURNS: food object for selected food and month from foods and prices tables.

```js
{
  id: 1,
  name: Apple,
  price: 1.25,
  image: '/path',
  nzGrown: true
  lastMonth: 1,
  firstMonth: 6,
  details: 'grown locally'
}
```
# Notes on writing DB Functions

!!! Be sure to convert `reo_name` as `reoName` in db functions.
!!! Used testEnvironment.js in db folder to create tests. 

