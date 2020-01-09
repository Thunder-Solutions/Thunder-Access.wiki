# How to use the Accessibility Layer - Overview
Although a lot of features are provided, there is only one exported function in the package.  It is both a named and a default export, so both of the following imports are valid, and they both import the same function.

```js
import { addAccessibilityRules } from 'accessibility-layer'

import myFnName from 'accessibility-layer'
```

If you are not able to use native module imports, you can add this as a UMD module instead by using the `unpkg` URL, like so.

```html
<script src="https://unpkg.com/accessibility-layer/umd/addAccessibilityRules.min.js"></script>
<script>
  // https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Object_destructuring
  const { addAccessibilityRules } = AccessibilityLayer
</script>
```

The function accepts a configuration object as its only argument, in which you can add three properties: `rules`, `methods`, and `root`.

 * The `rules` property contains an object using CSS selectors as keys, and as values, objects are used to configure the accessibility for all elements matching that selector.  Read more about that in the [rules](https://github.com/jonathandewitt-dev/accessibility-layer/wiki/Rules) section.

 * The `methods` property contains your own custom methods which can be connected to rules.  This separation allows them to be reused by many different rules.  Learn how to use them in the [methods](https://github.com/jonathandewitt-dev/accessibility-layer/wiki/Methods) section.

 * The `root` property allows us to scope the rules to a root element, which is `document.body` by default.  Read more about this in the [root](https://github.com/jonathandewitt-dev/accessibility-layer/wiki/Root) section.