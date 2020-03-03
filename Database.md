![](https://raw.githubusercontent.com/harakeke-2020/Final-Project-Be-Seasonable/master/ERD.png)

## Database Functions

Locations: `PATH`

`getInSeasonFoods(month)`  

RETURNS: Array of food Objects for a given month. Price is the mean of previous years for the selected month.

```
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
    }
  ]
```

`getFoodDetails(month, id)`  

RETURNS: food object for selected month(month) and food(id) from joined foods and prices tables.

```
{
  id: 1,
  name: 'Apple',
  reoName: 'Aporo',
  month: 2,
  price: 1.25,
  image: '/path',
  nzGrown: true,
  lastMonth: 1,
  firstMonth: 6,
  details: 'grown locally',
  averagePrice: $2.50,
  infoLink: 'facts',
  chart: 'WNZOpEoBKRyz4hBh-kpiumjjAxI9LmsSz'
}
```
# Notes on writing DB Functions

1. Be sure to convert the following column names in the db functions:
* `reo_name` as `reoName`
* `nz_grown` as `nzGrown`
* `last_month` as `lastMonth`
* `first_month` as `firstMonth` 
* `average_price` as `averagePrice`
* `info_link` as `infoLink`

2. Used testEnvironment.js in db folder to create tests. 

