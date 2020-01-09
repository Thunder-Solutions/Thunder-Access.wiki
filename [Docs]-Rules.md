# Documentation - The `rules` property
Rules are akin to CSS rules, in that they are a set of properties that apply to every element matching the given selector.  But instead of styles, attributes are applied.  Just like CSS, when an element's attributes are changed, the rules are reevaluated.  In other words, if your rule is attached to `.nav` and you remove `class="nav"` dynamically, any attributes applied by that rule will be removed along with it.  If it is added back again later, the attributes will apply once more.  CSS selector specificity rules apply as well, thanks to [this helpful package](https://www.npmjs.com/package/specificity).  Any attributes applied inline are prioritized above all other rules.  There is no equivalent `!important` override, and may or may not be available in a future version, since the use of `!important` is strongly discouraged anyway.

You can add `aria-*` attributes by assigning an object to the `aria` property, in which you may provide any number of ARIA attributes minus the `aria-` prefix.  In other words `{ aria: { hidden: true } }` will become `<i aria-hidden="true"></i>`.  You can also add any other attributes you may need in the `attr` property, since not all features related to accessibility are covered by ARIA, such as `alt` or `tabindex`.  In fact, [it may be best to shy away from ARIA](https://www.accessibility-developer-guide.com/knowledge/aria/bad-practices/) in many cases, since it's still not fully supported.

**NOTE**: Flexibility was an important factor in the creation of this package, hence, these rules have very few limitations.  You may *not* use these rules to define certain attributes, including `class`, `id`, `style` or any `on[event]` listener.  **Do not abuse this feature**.  If any attributes are not directly related to accessibility, *they should not be defined here*.  If you must change the appearance or functionality of an element, you should use a class toggle within a [method](https://github.com/jonathandewitt-dev/accessibility-layer/wiki/Methods) instead.

With all that in mind, there's just one more feature that may be used specifically for providing text intended to be read by screen readers while being visually hidden.  `aria-label` doesn't work consistently across browsers, and isn't necessarily intended to be a solution for every kind of screen reader-only text.  For this reason, many people opt to create a visually hidden text element in their markup, but that ends up creating more clutter.  Instead, you can once again add it to the accessibility layer with the handy property called `screenReaderOnly`, to which you can pass a text string.  *This will generate a span tag* and prepend to the beginning of the current element.  Use it with caution, as it may interfere with certain CSS selectors, for example `:first-child`.  Just like everything else, this element will be removed if the selector no longer matches the element, and its text will be replaced by any rule with a more specific selector.

To demonstrate these features, let's have another look at the example code.
```html
<button class="menuBtn">
  <img class="menuIcon" href="bars.png"> Menu
</button>
<nav id="Menu" class="menu">
  <a href="/">Home</a>
  <a href="/about">About</a>
  <a href="/more">More</a>
</nav>
```
```js
addAccessibilityRules({
  rules: {

    '.menuBtn': {
      aria: {
        owns: 'Menu',
        haspopup: true,
        expanded: false
      }
    },

    '.menuIcon': {
      aria: {
        hidden: true
      },
      attr: {
        alt: '',
        tabindex: -1
      }
    },

    '.menu': {
      aria: {
        hidden: true
      },
      screenReaderOnly: 'Website navigation menu'
    }

  }
})
```

The output in the browser will look like this:

```html
<button class="menuBtn" aria-owns="Content" aria-haspopup="true" aria-expanded="false">
  <img class="menuIcon" href="bars.png" alt="" tabindex="-1" aria-hidden="true"/>
  Menu
</button>
<nav id="Menu" class="menu" aria-hidden="true">
  <span style="position: absolute; z-index: -9999999; opacity: 0;">Website navigation menu</span>
  <a href="/">Home</a>
  <a href="/about">About</a>
  <a href="/more">More</a>
</nav>
```

Now screen readers know to associate that button with the content, and the content is hidden by default.  But this toggle button still doesn't reveal the content just yet.  Let's add two more properties called `mouse` and `keyboard`.

Instead of attributes, these properties assign events.  The possible keys inside the `mouse` object are `click`, `enter`, and `leave`, which correspond directly to the JavaScript events `click`, `mouseenter`, and `mouseleave`, respectively.  However, each item in the `keyboard` object always assigns to the `keydown` event, so each property instead represents [exactly which key](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key/Key_Values) was pressed.  In most cases, the `keydown` event should work fine, but if for some reason you need to use `keypress` or `keyup`, you can use the `keyboardEvent` property to override it.  This property is another sibling of `keyboard`.

The value for each of the above is expected to be an array of strings which represent methods defined in the [methods](https://github.com/jonathandewitt-dev/accessibility-layer/wiki/Methods) object.

```js
'.toggleBtn': {
  // ...
  mouse: {
    click: ['toggleContent']
  },
  keyboard: {
    ArrowDown: ['toggleContent', 'focusNext']
  },
  keyboardEvent: 'keyup'
}
```