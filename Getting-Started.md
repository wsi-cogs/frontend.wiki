## Libraries in use

The frontend uses the following libraries heavily:

- [React]
- [Redux]
- [React Redux]
- [Redux Thunk]
- [React Router] (but mostly only in one file)

Many other libraries are used as well (it's JavaScript, what do you expect?), but typically, either they're not critical to understanding how the application works or it's very obvious what they do. In particular:

- [Axios] is a promise-based JavaScript HTTP client
- [immutability-helper] provides some syntax sugar for creating a mutated copy of an object
- [React Bootstrap] provides React components for Bootstrap (NB: we use [the old version](https://5c507d49471426000887a6a7--react-bootstrap.netlify.com/) with Bootstrap 3)

Be aware that most dependencies are months or years out of date, so documentation for the most recent versions may not be useful.

## Where to start

The entrypoint for the application is [`src/index.js`]. This file:

- sets up the Redux store, and installs the Redux Thunk and Connected React Router middlewares
- contains the root component, `App`, which:
  - installs Axios interceptors to catch unhandled errors and cache/deduplicate in-flight network requests
  - fetches some basic data (e.g. the ID of the currently logged-in user) that the rest of the application uses
  - uses React Router to display other components depending on the path the user has navigated to (with an ugly special case to display a nicer error if a student tries to access the portal before they have been invited to the first rotation)
- renders the `App` (and the `Provider` from React Redux) into the element with ID `root` (located in [`public/index.html`])

[Axios]: https://github.com/axios/axios
[immutability-helper]: https://github.com/kolodny/immutability-helper
[React]: https://reactjs.org/
[React Bootstrap]: https://react-bootstrap.github.io/
[React Redux]: https://react-redux.js.org/
[React Router]: https://reacttraining.com/react-router/
[Redux]: https://redux.js.org/
[Redux Thunk]: https://github.com/reduxjs/redux-thunk

[`src/index.js`]: https://github.com/wsi-cogs/frontend/blob/master/src/index.js
[`public/index.html`]: https://github.com/wsi-cogs/frontend/blob/master/src/index.js