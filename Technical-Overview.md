# Table of Contents

1. [Project Structure](#1-project-structure)
2. [Understanding the Data Model](#2-understanding-the-data-model)
3. [Data Storage/Persistence](#3-data-storagepersistence)
4. [React/Redux Conventions](#4-react-redux-conventions)
5. [Metaprogramming](#5-metaprogramming)
6. [Settings](#6-settings)
7. [Schema Versions](#7-schema-versions)
8. [Mobile Testing](#8-mobile-testing)
9. [Mobile Editing Mode](#9-mobile-editing-mode)

# 1. Project Structure

- [`/src/App.css`](https://github.com/cybersemics/em/blob/dev/src/App.css) - Styles
- [`/src/constants.js`](https://github.com/cybersemics/em/blob/dev/src/constants.js) - Constant values
- [`/src/globals.js`](https://github.com/cybersemics/em/blob/dev/src/globals.js) - Ugly global variables that should be refactored
- [`/src/action-creators`](https://github.com/cybersemics/em/tree/dev/src/action-creators) - Redux action creators
- [`/src/components`](https://github.com/cybersemics/em/tree/dev/src/components) - React components
- [`/src/hooks`](https://github.com/cybersemics/em/tree/dev/src/hooks) - Custom React hooks
- [`/src/reducers`](https://github.com/cybersemics/em/tree/dev/src/reducers) - Redux reducers
- [`/src/selectors`](https://github.com/cybersemics/em/tree/dev/src/selectors) - Select and compute values from state
- [`/src/shortcuts`](https://github.com/cybersemics/em/tree/dev/src/shortcuts) - Keyboard and gesture shortcuts
- [`/src/util`](https://github.com/cybersemics/em/tree/dev/src/util) - Miscellaneous

# 2. Understanding the Data Model

Although **em** is rendered as a [hierarchy](https://github.com/cybersemics/em/wiki/Glossary#hierarchy), the basic data structure is a *graph* rather than a *tree*. Edges connect [thoughts](https://github.com/cybersemics/em/wiki/Glossary#thought) and [contexts](https://github.com/cybersemics/em/wiki/Glossary#context). The main difference from a tree is that nodes may have multiple parents, or in **em** terminology, *thoughts* may appear in many *contexts* (just as *contexts* can contain many *thoughts*, thus a many-to-many relationship).

e.g. The *thought* with *value* `'x'` appears in *contexts* `['A', 'B']` and `['C']`:

- A
  - B
    - x
- C
  - x

Enter `Ctrl + Shift + S`, or click the <img width="31" alt="Screen Shot 2020-03-27 at 7 09 58 AM" src="https://user-images.githubusercontent.com/750276/77759260-0edb9480-6ffa-11ea-8656-223550ff4a3f.png"> button in the toolbar to activate the Context View on a given thought. This will show all the contexts that a thought appears in.

The thought being edited is tracked by `state.cursor`, which is a [Path](https://github.com/cybersemics/em/wiki/Glossary#path). There are infinitely many *paths* to a *thought*, since the context view allows jumping across the [hierarchy](https://github.com/cybersemics/em/wiki/Glossary#hierarchy) and circular *paths* are allowed. Generally paths are converted into *contexts* to do anything useful.

Given the string *value* of a *thought*, you can retrieve a *Thought* object from the underlying `thoughtIndex` using `getThought`. This object contains a list of its *contexts*.

Given a *context* (e.g. `['A', 'B']`), you can retrieve its thoughts from the underlying `contextIndex` using `getThoughts`.

*See [Glossary](https://github.com/cybersemics/em/wiki/Glossary) for more details.*

# 3. Data Storage/Persistence

Thoughts are stored in the underlying objects `thoughtIndex` and `contextIndex`, which map hashed values to contexts and hashed contexts to values, respectively. These structures are stored in the following locations:

- state (Redux)
- local (IndexedDB via Dexie)
- remote (Firebase) [optional; if user is logged in]

The syncing logic is a bit ad hoc and in need of refactoring. Syncing is complex due to offline mode.

*See: [sync.js](https://github.com/cybersemics/em/blob/dev/src/util/sync.js)*

# 4. React/Redux Conventions

Some of these are works in progress. Exceptions must be well-justified.
 
- Fat reducers, thin action-creators. Reducers are easier to compose, test, and allow hot reloading.
- Action-creators should return an object or thunk that can be dispatched.
- Action-creators, components, reducers, and selectors should use default export.
- Action-creators, components, reducers, and selectors should have filenames that match their function name (or the function name they are typically imported as).

# 5. Metaprogramming

Metaprogramming provides the ability to alter **em**'s behavior from within **em** itself through *dynamic thoughts*. Dynamic thoughts begin with `=` and are hidden unless `showHiddenThoughts === true` (toggled in the toolbar). Generally a dynamic thought will affect its parent thought.

- `=hidden` The thought is only displayed when `showHiddenThoughts === true`.
- `=bullets` Hide the bullets of a context. Options: `Bullets`, `None`.
- `=focus` When the cursor is on this thought, hide parent and siblings for additional focus. Options: `Normal`, `Zoom`.
- `=immovable` The thought cannot be moved.
- `=label` Display alternative text, but continue using the real text when linking contexts. Hide the real text unless editing.
- `=note` Display a note in smaller text underneath the thought.
- `=options` Specify a list of allowable subthoughts.
- `=pin` Keep a thought expanded. Options: `true`, `false`.
- `=pinChildren` Keep all thoughts within a context expanded. Options: `true`, `false`.
- `=readonly` The thought cannot be edited, moved, or extended.
- `=style` Set CSS styles on the thought. May also use `=children/=style` or `=grandchildren/=style`.
- `=uneditable` The thought cannot be edited.
- `=unextendable` New subthoughts may not be added to the thought.
- `=view` Controls how the thought and its subthoughts are displayed. Options: `List`, `Table`, `Prose`.

# 6. Settings

User settings are stored as metaprogramming thoughts within `__EM__/Settings/`. See [`INITIAL_SETTINGS`](https://github.com/cybersemics/em/blob/dev/src/constants.js#L168-L269).

# 7. Schema Versions

The version of the data schema is stored in `schemaVersion`, allowing for systematic migrations. 

*See: [`SCHEMA_*` constants](https://github.com/cybersemics/em/blob/dev/src/constants.js#L81)*

# 8. Mobile Testing

Localhost can be tunneled to a public url for mobile testing purposes using ngrok. This is easy to set up but much slower than using the remote debugging functionality of browsers such as Safari.

To allow logins, the ngrok domain must be added to [Firebase Authorized Domains](https://console.firebase.google.com/u/0/project/em-proto/authentication/providers).

```sh
ngrok http 3000
```

# 9. Mobile Editing Mode

There is a state variable on mobile called `editing` that is `true` if there is an active browser selection. When the user closes their mobile keyboard, `editing === false`. This allows the user to navigate from thought to thought without opening the keyboard. Thus `setCursor` may be called *without* restoring the browser selection in order to prevent the keyboard from opening. To enter `editing` mode, the user initiates a shortcut like `newThought` or taps on the cursor thought.