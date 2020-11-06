## Scoping Styles to a component
* :host selector
* Scoped shadow DOM styles can affect - the shadow tree (the rendered template) the component itself, and children.

## WTF is the right way to apply global styles to Web Components?
[CSS shadow parts](https://meowni.ca/posts/part-theme-explainer/) proposal? CSS custom properties in specific cases.
* :host styles can be overriden by styles outside of the shadow tree

## WTF is the right way to manage application state?