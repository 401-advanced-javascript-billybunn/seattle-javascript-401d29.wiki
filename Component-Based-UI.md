### JSX
JSX is a type of syntax that merges JavaScript and HTML markup together. It's a visually easier way to write markup with JavaScript. It almost looks like a templating language. 

It might seem nasty to mix together these two technologies (may not seem to follow the _separation of concerns_ principle at first), but really it makes sense for UI work—logic and markup will always go together in a changing UI, so React doesn't separate these technologies. Rather, it separates concerns by grouping JSX into React **modules**. 

JSX produces React "elements" that can be rendered to the DOM and re-rendered as they change. Elements represent what you want to see rendered to page.

### Rendering Elements
Every React element is rendered by the React DOM in a `<div>` within `index.html` with an `id="root"`. 