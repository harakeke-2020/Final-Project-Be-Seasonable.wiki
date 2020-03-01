# API Functions

## getInSeasonFoods

`getInSeasonFoods(month)` takes month as a number and returns an array of objects with a name, price, image, last month and first month property. 

## Response

```
[
  {
    id: 1,
    name: 'Apple',
    reoName: 'āporo',
    price: 1.25,
    image: '/path',
    nzGrown: true
    lastMonth: 6,
    firstMonth: 2
  },
  {
    id: 2,
    name: 'Banana',
    reoName: 'panana',
    price: 2.50,
    image: '/path',
    nzGrown: true
    lastMonth: 10,
    firstMonth: 3
 }
]
```
## getFoodDetails

`getFoodDetails(month, id)` takes month and id as a number and returns an array of objects with a name, price, image, last month and first month property. 

## Response

```
[
  {
    id: 1,
    name: 'Apple',
    reoName: 'āporo',
    price: 1.25,
    image: '/path',
    nzGrown: true
    lastMonth: 6,
    firstMonth: 2
  }
]
```