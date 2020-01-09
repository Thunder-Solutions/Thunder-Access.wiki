# Setting the root element
By default, the main function will treat `document.body` as the root element.  If you pass your own element to the `root` property, all rules in this function call will be scoped to that particular element.  This is especially useful if you are using a component system, and you'd like to keep each component's accessibility rules independent from each other.

```js
addAccessibilityRules({

  rules: {
    // ...
  },

  root: document.querySelector('.component')
})
```