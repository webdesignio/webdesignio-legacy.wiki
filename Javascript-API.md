The API is still work in progress. Check the progress for the client API in [#8](https://github.com/webdesignio/webdesignio/pull/8).

# Server

Coming soon ...

# Client

## `findAndRender(components, opts)`

This finds all components on the page and bootstraps them. The following `opts` are supported:

 * `initialContent` - The initial content of the page to edit.

The following props are passed to each component:

 * `initialState` - The initial state.
 * `store` - The store which can be used to subscribe to state updates.
 * `onUpdate(object)` - A function which should be called to update the content of the current page / object.
 * `setEditable(bool)` - A function which can be called to toggle the editing state of the page.
