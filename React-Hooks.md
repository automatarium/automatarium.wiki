
## General Purpose Hooks
Hooks useable anywhere in the project.

### `useEvent.js`
Helpful shortcut for registering, handling and cleaning up event listeners.
If dependencies are provided then the event listener is re-registered when any dependencies change
in the same fashion as the `useEvent` hook.

```js
// Sample Usage //
useEvent('click', () => {
  console.log(`User clicked button. Current name: ${name}`)
}, [name])
```

### `useActions.js`
Defines all actions which can be triggered directly or using hotkeys. This hook returns the list of actions including the hotkey labels and handler functions for each.

A flag can be set when this hook is called to register the hotkey listener. This should only be performed once on the desired pages.

### `useAuth.js`
Handles authentication with firebase and returns the currently authenticated user along with loading and error information.

## Single-Use Hooks
Hooks intended for specific uses and defined for the purpose of extracting state-management logic from components.

### Interactivity Hooks
These are single-use hooks intended specifically for use in the `EditorPanel` component.
These hooks register events and manage state to enable interactivity with the components in the SVG panel.
Heavy use of scoped synthetic events is used to decouple the rendering logic in components such as `GraphView` with this interactivity.

For example, suppose the `GraphView` component renders a `StateCircle` component. If the user clicks on that `StateCircle` component then it will raise a `state:mousedown` event. This event is then caught by various interactivity hooks such as the `useStateDragging` and `useStateSelection` hooks (registed on the `EditorPanel` component) to manage interactions with that `StateCircle` component. A similar process occurs for all interactable resources.

### `useResourceDragging.js`
A generic hook which can be configured to handle updating the position of any resource in response to a user click and drag interaction.  
This is not used directly but instead extended by other hooks such as the `useStateDragging` hook.

### `useResourceSelection.js`
A generic hook which can be configured to handle updating the selected state of any resource in response to a user click.  
This is not used directly but instead extended by other hooks such as the `useStateSelection` hook.

### `useCommentCreation.js`
Handles creating comments when the user clicks on the graph view with the comment tool selected.

### `useCommentDragging.js`
Handles dragging comments in response to a user click and drag interaction. Uses the `useResourceDragging` hook.

### `useCommentSelection.js`
Handles selecting comments in response to a user click interaction. Uses the `useResourceSelection` hook.

### `useStateCreation.js`
Handles creating states when the user clicks on the graph view with the state tool selected.

### `useStateDragging.js`
Handles dragging states in response to a user click and drag interaction. Uses the `useResourceDragging` hook.

### `useStateSelection.js`
Handles selecting states in response to a user click interaction. Uses the `useResourceSelection` hook.

### `useTransitionCreation.js`
Handles creating transitions when the user clicks and drags between two states or clicks on a single state.

### `useTransitionSelection.js`
Handles selecting transitions in response to a user click interaction. Uses the `useResourceSelection` hook. 

## Project Management Hooks
Hooks for saving and syncing automatarium projects.

### `useSyncCurrentProject.js`
Syncronises the currently open project (from `useProjectStore`) with the backend. Updates the current project to either the local project or the project from the backend dependent on which has the more recent `dateEdited` propery. The `loading` property returned by this hook is used to determine when the `Editor` page has lodaded.

### `useSyncProjects.js`
Syncronises the local projects and the projects stored by the backend. This occurs any time the list of projects in `useProjectsStore` is updated (i.e by the `useAutoSaveProject` hook). Resolves conflicts between projects with the same ID by preferring the project with the more recent `dateEdited` property

### `useAutosaveProject.js`
Periodically saves the state of the `useProjectStore` project into the `useProjectsStore` store if the project has changed since.
Uses the `lastChangedDate` property of the `useProjectStore` to determine if a save is necessary.
Updates the `lastSaveDate` of the `useProjectStore` store when a date occurs.
## Other Single-Use Hooks

### `useContextMenus.js`
Listens for context menu events raised by actions and raises the appropriate context menu event.

### `useImageExport.js`
Contains the logic for exporting images generated from projects. 

## :egg: Eggs
Hooks which may or may not be implementing various easter :egg:s.

### `useDibEgg.js`
:egg:

### `useEgg.js`
:egg:
