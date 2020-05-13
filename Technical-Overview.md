# Table of Contents

1. [Project Structure](#1-project-structure)
2. [Understanding the Data Model](#2-understanding-the-data-model)
3. [Data Storage/Persistence](#3-data-storagepersistence)
4. [React/Redux Conventions](#4-reactredux-conventions)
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

## 2.1. Normal View

In normal view (default), a `Path` (an ordered sequence of thoughts that the user has navigated) is converted to a `Context` (an unordered set of thoughts that may contain subthoughts). Then the subthoughts of the `Context` are rendered as children in the tree. These subthoughts are retrieved in `O(1)` via `getThoughts`.

```
- a
  - m [cursor] 
    - x
    - y
- b
  - m
    - y
    - z
```

e.g. the `Path` `[{ value: 'a', rank: 0 }, { value: 'm', rank: 0 }]` is converted to the `Context` `['a', m']` (implemented as an array but technically should be unordered). Then the `Context` is passed to `getThoughtsRanked` (which calls `getThoughts` and sorts the results by rank) which returns a list of `Child` thoughts: `[{ value: 'x', rank: 0 }, { value: 'y', rank: 1 }]`.

NOTE: Thoughts are rendered in a tree, but the underlying data structure is *not* a tree. If the underlying data structure were a tree, then we would say that `x` is a child of `m`. This is not exactly correct in **em**! `x` is a child of not just any `m`, but specifically the `Context` `['a', 'm']`. It is not the child of `['b', 'm']`! However it may also be a child of a totally different context, say `['t', 'u', 'v']`, i.e. it may have multiple parents.

### 2.1.1. Normal View Subthoughts

One can imagine rendering thoughts in the Normal View recursively. The `Path` of each `Child` is converted to a `Context`, which is used to determine its own `Child` thoughts. This creates a nested hierarchy of thoughts.

## 2.2. Context View

In context view, instead of converting the `Path` to a single `Context`, the head of the `Path` is used to look up all of the contexts in which that value appears. Then the contexts are rendered as children in the tree. These contexts are retrieved in `O(1)` via `getContexts`.

NOTE: The ranks of the contexts are autogenerated and do not correspond with the rank of the thought within its context, but rather the sorted order of the contexts. This allows the rendering logic to handle ordering agnostically, but it does add some complexity when editing thoughts within the context view.

(`~` indicates context view)

```
- a
  - m~ [cursor]
    - a
    - b
- b
  - m
    - y
    - z
```

e.g. The head value 'm' is retrieved from the `Path` `[{ value: 'a', rank: 0 }, { value: 'm', rank: 0 }]`. Then `m` is passed to `getContextsSortedAndRanked` (which calls `getContexts`) and returns a list of contexts: `[{ context: ['a'], rank: 0 }, { context: ['b'], rank: 1 }]`. 

### 2.2.1. Context View Subthoughts

Again we can imagine rendering thoughts recursively to create a nested hierarchy. The `Child` thoughts that are generated from the list of contexts mentioned above can render their own `Child` thoughts (defaulting to Normal View). But what `Context` to use? When the parent is in Normal View, a `Path` is converted to a `Context`. When the parent, is in Context View, e.g. `['a', 'm']`, we have direct access to the `Context` not from a `Path` but from `getContexts('m')`: `[{ context: ['a'], rank: 0 }, { context: ['b'], rank: 1 }]`. We then combine the desired `Context` with the head thought to render the expected `Child` thoughts. See the following example.

```
- a
  - m~
    - a [cursor]
      - x
      - y
    - b
- b
  - m
    - y
    - z
```

e.g. The contexts for `m` are `[{ context: ['a'], rank: 0 }, { context: ['b'], rank: 1 }]`. Since the `cursor` is on ['a', 'm', `a`], only the subthoughts of `{ context: ['a'], rank: 0 }` need to be rendered (not the other context: `{ context: ['b'], rank: 0 }`). Take the `Context` `['a']` and add the head thought 'm' to get a new `Context` `['a', 'm']`. Then the `Child` thoughts to render are retrieved from `getThoughts(['a', 'm'])`.

NOTE: The `cursor` here is *circular`. Thus the underlying data structure allows for cycles. Not something a tree or  DAG can do!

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