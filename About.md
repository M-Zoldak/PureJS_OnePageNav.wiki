# PureJS_onePageNav wiki

The PureJS_onePageNav library is designed to dynamically manage states of navigation links based on scroll offset. It comes with several options that allow customize page navigation working as intended.

You can check up the demo at [Github Pages](https://matheoz-sys.github.io/PureJS_onePageNav/demo/)

## Main functionalities

- dynamically update nav links accordingly to reached section
- update hash accordingly to nav link or section
- choosing which link should be default active if none section reached
- exactly matching sections and no section zones with exact match option
- allows to set classes on links parents like [li, nav], not only anchor tags
- enforcing script loading only if suits defined URL paths
- defining distance from top, at which section should be changed
- visualization line for easier understanding
- changing options while script working

Most options that can be changed after initialization are implemented inside demo. Another functionalities weren't checked yet, but they should work properly.

## Initializing
All options has to be set inside object in `constructor` at first place, like in default contructor

```JavaScript
new onePageNav({
    navLinksSelector = "nav a", 
    defaultLinkActive = true, 
    classOnAnchorTag = true, 
    changeOffset = 50, 
    parentsObtainingActiveClass = [], 
    setClassesOnSections = false, 
    debugLine = false, 
    exactMatch = false, 
    allowedPaths = undefined, 
    anchorActiveClass = "active", 
    sectionActiveClass = "active", 
    differentActiveAnchor = undefined, 
    updateHash = false, 
    saveHashBetweenSections = true,
    onChange = [], 
})
```

Best way to update values and reinitialize the script is to use set method `set`.
``` JavaScript
onePageNav.set("value", "option").
```
Values can also be independently updated using `onePageNav.refresh()` method.