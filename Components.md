### `Button`

The code returns a wrapper with relevant values for a custom button that can display text or icon based on the argument provided.

### `CommentRect`

The comment tool enables the user to draw a rectangle with their text and interact with it through custom events and store, utilizing selection and view stores to manage its state and size.

### `ContextMenus`

The code produces custom right-click menus with JSON-like arrays for context-specific components, utilizing the useActions hook to define the functionality of each menu item, and useEvent to detect and display the appropriate dropdown menu.
      
### `Dropdown`

The component produces a wrapper containing information passed to the dropdown.

### `EditorPanel`

EditorPanel comprises of various components for creating the main editor panel and custom hooks for interactivity, including selection and dragging of states, transitions and comments, using several other components such as GraphContent, GraphView, SelectionBox, TransitionSet, ContextMenus, and InputDialogs to render the panel.

### `Footer`

Simple component to display the footer on the landing page of the application.

### `GraphContent`

This component retrieves and renders project data including states, transitions, and comments in their respective positions and directions.

### `GraphView`

GraphView uses SVG element for drawing, dispatches mouse events, tracks browser resizing and manages view dragging while utilizing stores extensively.

### `Header`

Displays the header on the main page.

### `InitialStateArrow`

Contains the information for drawing the initial state arrow on a state.

### `Input`

Component to take user input

### `InputDialogs`

This component generates input dialogs for labels, comments, and states during editing/creation, and saves the information to the project store.

### `Label`

Responsible for handling some minor display styling for labels

### `Logo`

Responsible for drawing the planet in the top left of the page

### `Main`
Major component/wrapper for building pages

### `Menubar`
Responsible for drawing the menu bar at the top of the editor panel and handling edit/saving of the project name on the menu bar.

### `Menus`
Json Style arrays for creating the dropdown items in the menu bar dropdown tabs (file, edit, view, tools, help).

### `menuStyle`
Styling component for the menu bar

### `Modal`
 To do: describe what this does

### `Preference`
Component to display information with a label and a description.

### `ProjectCard`
Used when needing to draw a project card 

### `SectionLabel`
Used to split up different sections and give them headings.

### `SelectionBox`
This component draws a selection box that follows the mouse drag, and selects states, transitions, or comments based on the box's X/Y coordinates.

### `Sidebar`
Used to create styled buttons.

### `Sidepanel`
Responsible for drawing the sidepanel to the right of the editor panel, and the opening and closing of it.

### `Spinner`
A simple component that draws a loading-style icon where one is needed.

### `StateCircle`
This component draws state circles on the editor panel and dispatches custom mouse events when clicked.

### `Switch`
Adds a toggleable switch on the screen.

### `Table`
Global styling component for the table element.

### `Toolbar`
This component draws and manages the toolbar on the left side of the screen, sets the active tool based on user clicks, and allows custom tool functions via hooks and animations via Lottie files and Lucide-react icons.

### `Tracepreview`
Implementation of tracepreview in testing lab.

### `TransitionSet`
This component draws and handles mouse events for transitions and provides custom events 'transition:mouseup' and 'transition:mousedown'.




