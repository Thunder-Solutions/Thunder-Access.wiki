# What is the Accessibility Layer?
This package separates accessibility features from your scripts and templates.  Basically, it comes down to a separation of concerns, for better readability and maintainability.

HTML content is machine-readable, whereas CSS styles visually present that content in a human-readable way.  By the same token, accessibility features exist to present that content to the blind.  In this way, you might even say these features are like styles for the blind.  At this point, it's common knowledge among developers that embedding styles in HTML is a bad practice.  So, why do we still do it for accessibility?  Even functionality can easily get lost among our scripts.  Not only is it distracting to read, but it quickly becomes repetitive and difficult to maintain.  We need a solution that provides an extra layer to presentation, an "accessibility layer," if you will.  That's where this package comes in.

Turn this:
```html
<button
  class="menuBtn"
  aria-owns="Content"
  aria-haspopup="true"
  aria-expanded="false"
>
  <img
    class="menuIcon"
    href="bars.png"
    alt=""
    tabindex="-1"
    aria-hidden="true"
  /> Menu
</button>
<script>
  const menuBtn = document.querySelector('.menuBtn')
  const menu = document.querySelector('#Menu')
  menuBtn.addEventListener('click', () => {
    const expanded = menuBtn.getAttribute('aria-expanded') === 'true'
    menuBtn.setAttribute('aria-expanded', !expanded)
    menu.setAttribute('aria-hidden', expanded)
  })
</script>
```

... into this:
```html
<button class="menuBtn">
  <img class="menuIcon" href="bars.png"> Menu
</button>
```
```js
addAccessibilityRules({

  methods: {
    toggleMenu: utils => utils.toggleExpanded('.menuBtn', '#Menu')
  },

  rules: {

    '.menuBtn': {
      aria: {
        owns: 'Menu',
        haspopup: true,
        expanded: false
      },
      mouse: {
        click: ['toggleMenu']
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
    }

  }
})
```
