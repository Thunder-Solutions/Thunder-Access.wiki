# What are the benefits of the Accessibility Layer?
Up front, the most noticeable benefit is that you will no longer have a need for cluttering your template files with excessive attributes, nor your script files with common keyboard navigation functions.  All this clutter can be removed and neatly organized in a separate file altogether, so it can be easily maintained and shared across many templates.

Another benefit is the ability to add these features to your markup even if you have no control over the original templates.  We've all been there - we just got introduced to an existing project that's messy and hard-to-follow, and we just can't quite understand where that mysterious `<div>` is coming from!  Well, with a unique enough selector, you don't have to care about where it originates, you can still add any necessary attributes or functionality to it.  You don't even have to worry about when it loads, because the rules always update when a change in the DOM is detected.

```html
<div id="Page">
  <div>This darn div</div>
</div>
```

```js
addAccessibilityRules({
  rules: {
    '#Page > div:first-child': {
      aria: {
        hidden: true
      }
    }
  }
})
```

Finally, arguably the best benefit of all is that you don't have to worry about compatibility.  This package is framework-agnostic, and it will not conflict with your existing accessible HTML.  That's because anything added directly to your markup is considered "inline" and will remain there regardless of the rules you add.  Basically, it's just like CSS!