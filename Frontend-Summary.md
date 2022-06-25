The frontend is the largest part of the project and the portion to which the majority of development time has been put towards. It is a React.JS application built using the parcel bundler.

The React project is augmented using the ['Zustand'](https://github.com/pmndrs/zustand) and ['Goober'](https://goober.js.org/) libraries. Zustand provides data stores which enable simple app-wide sharing of state while Goober is utilised as a *css-in-js* solution for styling.

The frontend can be mentally split into two different areas. There is the `Editor` page where automata are viewed/edited/tested and then the other flat pages such as the `NewFile` and `About` pages. The majority of the projects value is provided on the `Editor` page and so this is the primary source of complexity and the largest portion of the frontend codebase.

The `Editor` page contains the `GraphView` SVG component to which states, transitions, comments etc are rendered to. The same component also takes care of transforming the rendered elements for the view. The SVG `viewBox` system is used in tandem with a zustand store (useViewStore) to keep track of and apply that view transform. The `Editor` page also contains the `SideBar`, `MenuBar`, `ToolBar` and other components used in editing/viewing/testing automata projects.

## Libraries

Various external libraries are used in the frontend portion of Automatarium. This section provides a breakdown of how each are used. To see the package versions please consult `/frontend/package.json`.

### `axios`
Axios is a HTTP client that provides a convenient API for making HTTP requests. We use it to make requests to the automatarium backend server. We set an 'interceptor' on a shared axios instance which adds an Authorisation header to each message sent out for authentication purposes. The axios instance is created and exported from `/frontend/src/services/index.js`

### `dayjs`
DayJS provides various date parsing utilities and has a very small size footprint. It has the same API as the popular momentjs.

### `firebase`
The firebase package provides helpful high-level utilities for interfacing with the firebase service. We use firebase for user authentication.

### `goober`
Goober is a super lightweight css-in-js solution that allows components to be wrapped with localised css-styles. Usage of goober is very similar to libraries such as `styled`, `styled-components` and `@emotion/styled`.

In Automatarium, we split our components into at least two files. The primary component file shares it's name with the component (in *PascalCase*) and defines the component. The associated style file (in *camelCase*) has 'Style' appended and uses `goober` to define the styles for the component.

### `immer`

We use immer alongside `zustand` for state management. Immer provides a convenient way to write functions which update immutable structures using a syntax that appears mutable. It synergises well with zustand to create easier-to-understand actions.

### `lodash.*`
Lodash is used throughout for utility methods so that we don't have to recreate the wheel for standard operations such as deep object comparisons. We purposely have only imported the required methods to keep the bundle size small.

### `lucide-react`
The react variant of the lucide icon library is used to provide SVG icons throughout the project. Check out [lucide's website](https://lucide.dev) for a browsable list of available icons.

### `react-a11y-dialog`
The react-a11y-dialog package is used to provide accessible modals in React. Check the `Modal` component to see how it is used and `Login.Modal` in `/src/pages/Login.js` for an example of how to use it.

### `react-hook-form`
React hook form provides automatarium an ergonomic and idiomatic way of managing state for HTML forms.

### `zustand`
As mentioned prior, Zustand is used for application-wide state management. Check the [Stores Page](./React-Stores.md) for more info about how zustand stores are used in Automatarium.
