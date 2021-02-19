## Passing an array or object to a component
* JSON Stringify
* use JS to set properties on an element.
* Events / Event bus?

## Scoping Styles to a component
* :host selector
Scoped shadow DOM styles can affect:
* the shadow tree (the rendered template - regular tags/selectors inside the component) 
* the component itself (:host selector)
* children (slotted components - ::slotted(p))

* You could also just not use the shadow dom at all, but still use features of web components

## WTF is with this flash of unstyled content?

## WTF is the right way to apply global styles to Web Components?
[CSS shadow parts](https://meowni.ca/posts/part-theme-explainer/) proposal? CSS custom properties in specific cases.
* :host and ::slotted styles can be overiden by styles outside of the shadow tree
* Inheritance / custom properties for theming.
* CSS Variables / Custom Properties for Styling a Specific Instance of a component
* [Options for styling web components](https://nolanlawson.com/2021/01/03/options-for-styling-web-components/)

## WTF is the right way to manage application state?

## Using Web Components with Frameworks

### React
* How to handle slots? Could use children to render as slots
* Requires a wrapping component to pass data (which must be strings) and handle events via refs.