# Component Static Element Testing

The header and footer components have sample tests written. These test will need to be changed as work is continued on the component. 

# Redux Testing

Redux testing will be needed after Redux is setup for the following components:

* Foodlist
* Waiting
* Error
* FoodDetails 

### Test-utils.js contains the renderWithRedux(){} function to mock store when doing front end component testing.

## /client/components/Waiting.test.jsx
Tests that Waiting.jsx Renders the gif placeholder while pending is true and that the component renders Null when pending is false'.

## /client/components/Error.test.jsx
Tests that Error.jsx Renders the error message when error is true and that the component renders Null when error is false'.

