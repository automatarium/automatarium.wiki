The source for the frontend is kept in `/frontend/src` and organised into directories. This page provides a breakdown of how these directories are organised.

### `src/config`
Contains the definitions of configuration variables, constants and public service keys for the project. For example, `src/config/rendering.js` contains constants such as `STATE_CIRCLE_SIZE` used when rendering the SVG GraphView.

### `src/hooks`
Contains all of the custom React hooks used in Automatarium. This includes both general-purpose and single-use hooks. Check the [Hooks Page](./React-Hooks.md) for more detail.

### `src/pages`
Contains all of the pages for the project. Pages are components rendered mutually exclusively dependent on the current path. For example, the `About` page might only be rendered if a user has entered `<automatarium-url>/about` in their browser. This routing logic is handled in `/src/index.js` using `react-router`.

### `src/providers`
Contains definitions for React providers used throughout the project. However creaing new providers is recommended-against; Hooks and stores should be prioritised over new Providers.

### `src/services`
Contains the definitions of external HTTP services used for various purposes in Automatarium. For example, the `project` service is an abstracted interface to the projects API of the backend. The index of this directory also creates and exports the `axios` instance used for all frontend-backend communications in each service.

All manually sent HTTP requests should originate from services defined in this directory.

### `src/stores`
Contains the zustand stores used throughout the project. Check out the [Stores Page](./React-Stores.md) for more detail.

### `src/util`
Contains miscellaneous general-purpose utilities shared across the app. A good measure for whether a method belongs in the utilities directory is whether it would be generally applicable to another seperate application entirely. For example `src/util/points.js` contains methods for working with points and vectors with a generally applicable API.

### `src/components`
Contains definitions of React components used throughout the project. This includes both general-purpose components such as `Button` and single-use components such as `GraphContent`. Some components may also be defined under page directories if small in size/complexity and only relevant to that page.

### `src/auth`
Contains utilities used for authentication and firebase interaction.
