## How to add utilities to Knife

Add a `.js` file to the `lib/knife` directory. The file should export an object with functions (do not rely on putting variables on this object, they will not be copied). The following is a simple example:

```javascript
// lib/knife/test.js

module.exports = {
  test: function () {
    console.log('yay :)');
  }
};
```

These utility functions will be mixed into the `lodash` library, so knife already has all of the lodash functions.