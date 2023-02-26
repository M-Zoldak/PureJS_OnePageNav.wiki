# PureJS_onePageNav wiki

The PureJS_onePageNav library is designed to modify navigation links dynamically based on scroll offset. It adds and removes active classes from the navigation links, indicating the current section being viewed by the user.

### Most important functionalities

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

## How to use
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
```
onePageNav.set("value", "option").
```
Values can also be independently updated using `onePageNav.refresh()` method.

# Customization options

## navLinksSelector
A selector targeting anchor tags in some kind navigations.

type: string

default: `"nav a"`

## differentActiveAnchor
A selector to element, which obtain class active, if none section was reached or none is active while using exact match option.

type: string

default: `undefined`

behavior: on undefined, first link in array will be set as active

## anchorActiveClass
Class name that will be added on anchor if section was reached

type: string

default: `active`

## sectionActiveClass
Class name that will be added on section when reached

type: string

default: `active`
## changeOffset
A distance from the top of page, that the next element must be scrolled to in order to be activated. Value given in precents (0-100)% - default (50)

type: number

default: `50`

## updateATagClass
Indicates if anchor tags should become `active` class.

type: boolean

default: `true`

## defaultLinkActive
Determines whether first link element should be set as active if no section reached. 
May be combined with `exactMatch` option and/or `elementDefaultActive` option, to set some other Element to become class instead of first link.

type: boolean

default: `true`
## setClassesOnSections
Indicates whether the element with a matching ID should have the active class added to it when it is reached.

type: boolean

default: `false`
## exactMatch
Value will change into undefined if offset isn't exactly in some of section - it means, you can clear hash or active class if target offset find itself between important sections.
You can use `saveHashBetweenSections`, to behave last section hash, but clear active class from nav link.

type: boolean

default: `false`
## updateHash
Updates hash accordingly to section. Might be combined with exact match option, and need to be activated to `saveHashBetweenSections` property makes any 

type: string

default: `false`
## saveHashBetweenSections
Automatically take last seen section id as hash, if current offset doesn't match any section.

conditions: `updateHash` and `exactMatch` options has to be set to true. Then if this value will be set to false, hash will be empty if offset doesn't match any section.

type: boolean

default: `true`
## parentsObtainingActiveClass
Array of selectors for closest parent elements, where class 'active' should be added or removed when section changes

type: array with selectors

default: `[]`

example usage to set classes on closest li and nav element
```JavaScript
{
    parentsObtainingActiveClass = ["li", "nav"]
}
```
## allowedPaths
Array with paths, where script will be evaluated e.g `['', '/', '/start']`. Path can be given as regex. Path will be matched using match function, it means for simple `["/start"]` path, every subsites like "/start/subsite..." will be matched. See useful regexes below.

type: array of regex

default: `[]`

Useful regexes:
- `^[^/]*/$` - use it to let script working only on root page - `"/"`
- `^/demo/$` - use to match exact site e.g. - `"/demo/"`

## onChange
Array of functions, that should be fired when section changes. Callback function receives onePageNav object: callback(this)

type: array

default: `[]`
## debugLine
Shows debug accordingly to offset in changeOffset option

type: string

default: `false`

# Another useful values
Those can be taken inside onChange method with `var.property`, 

## currentSection
Keeps active section after change.

## previousSection
Keeps active section before change.

## navLinks
Keeps all links matched to navLinksSelector value.

## sections
Array with all sections matched to navLinks.

## defaultActiveElement
Element that has been matched with `differentActiveAnchor` selector.

## Checking methods

If you want to check, where section finds itself accordingly to current offset, use one of these methods:
- `onePageNav.isExactlyInsideSection(section)`
- `onePageNav.isAboveSectionOffsetTop(section)`
- `onePageNav.isAboveSectionOffsetBottom(section)`
- `onePageNav.isBelowSectionOffsetTop(section)`
- `onePageNav.isBelowSectionOffsetBottom(section)`

Example
```Javascript
onChange: [callbackFunction(onePageNav){
    if(onePageNav.isBelowSectionOffsetBottom(onePageNav.sections[2])){
        onePageNav.sections[2].classList.add("section_above");
    } 
}]
```