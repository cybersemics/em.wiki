# Table of Contents

1. [Project Structure](#1-project-structure)
1. [Introduction](#2-introduction)
1. [Understanding the Data Model](#3-understanding-the-data-model)
<br/>3.1 [Data Types](#31-data-types)
<br/>3.2 [Views](#32-views)
1. [Data Storage/Persistence](#4-data-storagepersistence)
1. [React/Redux Conventions](#5-reactredux-conventions)
1. [Metaprogramming](#6-metaprogramming)
1. [Settings](#7-settings)
1. [Schema Versions](#8-schema-versions)
1. [Mobile Testing](#9-mobile-testing)
1. [Mobile Editing Mode](#10-mobile-editing-mode)

# 1. Project Structure

Most common source files and folders are shown below. Tests are located in `*/__tests__/` in their respective folders.

- [`/src/App.css`](https://github.com/cybersemics/em/blob/dev/src/App.css) - All the styles. New components should use styled components (particularly [@emotion/styled](https://emotion.sh/docs/styled)), but legacy styles are still kept in one giant stylesheet.
- [`/src/constants.js`](https://github.com/cybersemics/em/blob/dev/src/constants.js) - Constant values. For constants that are only used in a single module, start by defining them in the module itself. They can be moved to `constants.js` if they need to be used in multiple modules or if there is a strong case to define them separately, e.g. an app-wide configuration that may need to be changed or tweaked.
- [`/src/action-creators`](https://github.com/cybersemics/em/tree/dev/src/action-creators) - Redux action creators. Prefer reducers; only define an action creator if it requires a side effect. Use strings directly rather than defining an action type; I haven't found any benefit in practice for separate action type definitions as typos are immediately exposed. Use action creators rather than dispatching actions directly in order to gain type safety.
- [`/src/components`](https://github.com/cybersemics/em/tree/dev/src/components) - React functional components.
- [`/src/hooks`](https://github.com/cybersemics/em/tree/dev/src/hooks) - Custom React hooks. The project started before hooks were released, so we don't leverage them a lot, but we would like to use them more.
- [`/src/reducers`](https://github.com/cybersemics/em/tree/dev/src/reducers) - Redux reducers. Use [util/reducerFlow](https://github.com/cybersemics/em/blob/dev/src/util/__tests__/reducerFlow.ts) to compose reducers.
- [`/src/redux-enhancers`](https://github.com/cybersemics/em/tree/dev/src/redux-enhancers) - Redux enhancers
- [`/src/redux-middleware`](https://github.com/cybersemics/em/tree/dev/src/redux-middleware) - Redux middleware
- [`/src/selectors`](https://github.com/cybersemics/em/tree/dev/src/selectors) - Select, compute, and possibly memoize slices from state.
- [`/src/shortcuts`](https://github.com/cybersemics/em/tree/dev/src/shortcuts) - Keyboard and gesture shortcuts
- [`/src/util`](https://github.com/cybersemics/em/tree/dev/src/util) - Miscellaneous

# 2. Introduction

It's just a simple note-taking app! So why is it 25,000 lines of code??? Let me try to explain.

Start with a simple fact. There are at least 50 shortcuts that are available to the user for editing and navigating. Each of these shortcuts has a corresponding action-creator, reducer, and unit test. So that, along with the large number of `util` functions to make common operations easier, creates a large amount of code right off the bat.

| | | |
|-|-|-|
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/bindContext.tsx">bindContext</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/indentOnSpace.ts">indentOnSpace</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/pinOpen.tsx">pinOpen</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/bumpThoughtDown.ts">bumpThoughtDown</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/index.ts">index</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/pinSubthoughts.tsx">pinSubthoughts</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/clearThought.ts">clearThought</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/join.ts">join</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/proseView.tsx">proseView</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/collapseContext.tsx">collapseContext</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/moveCursorBackward.ts">moveCursorBackward</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/redo.ts">redo</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/cursorBack.tsx">cursorBack</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/moveCursorForward.ts">moveCursorForward</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/search.ts">search</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/cursorDown.tsx">cursorDown</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/moveThoughtDown.tsx">moveThoughtDown</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/splitSentences.tsx">splitSentences</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/cursorForward.tsx">cursorForward</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/moveThoughtUp.tsx">moveThoughtUp</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/subcategorizeAll.tsx">subcategorizeAll</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/cursorNext.tsx">cursorNext</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/newGrandChild.ts">newGrandChild</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/subcategorizeOne.tsx">subcategorizeOne</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/cursorPrev.tsx">cursorPrev</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/newSubthought.tsx">newSubthought</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/toggleContextView.tsx">toggleContextView</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/cursorUp.tsx">cursorUp</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/newSubthoughtTop.tsx">newSubthoughtTop</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/toggleHiddenThoughts.tsx">toggleHiddenThoughts</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/delete.tsx">delete</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/newThoughtAbove.tsx">newThoughtAbove</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/toggleSidebar.ts">toggleSidebar</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/deleteEmptyThoughtOrOutdent.tsx">deleteEmptyThoughtOrOutdent</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/newThoughtOrOutdent.tsx">newThoughtOrOutdent</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/toggleSort.tsx">toggleSort</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/exportContext.tsx">exportContext</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/newUncle.tsx">newUncle</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/toggleSplitView.tsx">toggleSplitView</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/extractThought.ts">extractThought</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/note.ts">note</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/toggleTableView.tsx">toggleTableView</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/home.tsx">home</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/openShortcutPopup.tsx">openShortcutPopup</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/undo.ts">undo</a> |
| <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/indent.tsx">indent</a> | <a href="https://github.com/cybersemics/em/blob/dev/src/shortcuts/outdent.tsx">outdent</a> |  |

Then there are a few features of **em** that make it more complex than a simple note-taking app:

- The data representation is not a simple tree structure. It's a contextual graph. That is, parents can have more than one child, and children can have more than one parent. Furthermore, children are not related to their parent through a simple pointer, but rather through a hashed representation of the entire ancestor chain, for example `projects/todo/person` is treated as the same parent as `project/ToDo/person` since case and plurality is ignored. That's a very brief and unsatisfying explanation, but it gives you a sense of how the data structure is nontrivial!
- The app is offline first and supports syncing across multiple devices, including IndexedDB and Firebase. For better or worse (mostly worse), this is done without a library. There is some complex logic for handling push, pull, and reconciliation.
- The app works as a PWA with a gesture system and detailed control of the caret during editing, which requires some browser-specific code to get right. **em** is one of the only graph-style note-taking apps that's designed specifically for the mobile experience.

Voilà! A simple note-taking app :).

# 3. Understanding the Data Model

If you open up **em** and create some thoughts, it will look like a typical nested hierarchy: parents and children, and children of children, etc. However, although **em** is rendered as a [tree](https://github.com/cybersemics/em/wiki/Glossary#hierarchy), the underlying data structure is a *graph*. The main difference from a tree is that nodes may have multiple parents, or in **em** terminology, *thoughts* may appear in multiple *contexts*.

e.g. The thought `'x'` below appears in two different *contexts* `{ A, B }` and `{ C }`. In a tree, the two `x` thoughts would be totally separate and independent. In **em**, they are considered the same thought. The string value of a thought is its identity. This will have implications for adding, editing, and deleting thoughts.

Here is an example thought structure will be used throughout this section:

```
- A
  - B
    - x
    - y
- C
  - x
```

The following sections will clarify the basic data types and two main views.

## 3.1. Data Types

### 3.1.1. Thought

Due to the contextual nature of **em**, a *thought* is represented by a few different data types. At the most basic level, a *thought* is simply a string. Sometimes, however, it refers to a `Child`, described below.

**Usage Tip**: Use `getThought(State, string)` to get an object that represents all instances of a thought with the given value. This object contains a list of its `Contexts`.

### 3.1.2. Context

A `Context` is an unordered set of thoughts. It may be designated in set notation, `{ A, B }`, `{ C }`, or array notation, `['A', 'B']`, `['C']`, since it is implemented as an array in the current version of **em**. It is helpful to continue to think of a `Context` as an unordered set so that it is clearly distinguished from a `Path`, which is an ordered list of thoughts, described below. It is admittedly can be confusing to know when to treat a `Context` as ordered or unordered. This is an area of improvement.

Why are `Contexts` important? They serve as the *parents* of thoughts. A thought can only be a child of a `Context`, not another thought!

e.g. The following shows a list of thoughts and the contexts they belong to.

```
Thought → Context
A → [ROOT]
B → ['A']
x → ['A', 'B'], ['C']
y → ['A', 'B']
C → [ROOT]
```

`y` is *not* a child of `B`. It is a child of `['A', 'B']`. This is because there may be many different `B` thoughts. `y` exists in a specific context. A thought may appear in many contexts, as can be seen by `x`. `x` appears in `['A', 'B']` and `['C']`.

This is where the data model of **em** is different than a typical outliner. Always remember that thoughts can be children of contexts, not other thoughts, and everything will flow from there.

### 3.1.3. Child

We can identify a thought in general with its string value, e.g. `C`. When a thought appears in a `Context` however, it needs a `rank` to determine its sort order and differentiate it from duplicate thoughts. A ranked thought is called a `Child`.

So the same list of thoughts shown above could be written with their ranks:

```
Child → Context
{ value: 'A', rank: 0 } → [ROOT]
{ value: 'B', rank: 0 } → ['A']
{ value: 'x', rank: 0 } → ['A', 'B']
{ value: 'x', rank: 0 } → ['C']
{ value: 'y', rank: 1 } → ['A', 'B']
{ value: 'C', rank: 1 } → [ROOT]
```

**Usage Tip**: Use `getThoughts(State, Context)` or `getThoughtsRanked(State, Context)` to get a list of `Child` thoughts within a given context.

#### 3.1.3.1. Rank

A rank is a `number` used to determine sort order within a context. Rank is also used to differentiate two thoughts with the same value in the same context.

Ranks are unique within a single context. There is no relationship between ranks across contexts. 

Ranks are relative; the absolute value does not matter. What matters is only if a rank is greater than or less than other ranks in the same context. 

A `newThought` will be assigned a rank depending on where it is inserted:

- at the end of a context → rank of last thought + 1
- at the beginning of a context → rank of first thought - 1 (may be negative!)
- in the middle of a context → rank halfway between surrounding siblings (may be fractional!)

Fractional ranks allow new thoughts to efficiently be inserted in between siblings without having to modify the ranks of any existing thoughts.

`importHTML` autoincrements the ranks of imported thoughts across contexts for efficiency. This results in ascending ranks within a context, though the starting rank will be different in each context.

### 3.1.4. Path

The thought being edited is tracked by `state.cursor`, which is a [Path](https://github.com/cybersemics/em/wiki/Glossary#path), or an ordered list of `Child` thoughts. When the user clicks on `A` in our example, `state.cursor` will be set to `[{ value: 'A', rank: 0 }]`. Navigating to an adjacent thought will append that thought to the `cursor`. So hitting `ArrowDown` on `A` will set the `cursor` to `[{ value: 'A', rank: 0 }, { value: 'B', rank: 0 }]`.

NOTE: `Child` thoughts within a `Path` may have the same rank, since they belong to different `Contexts`. For example, `A` and `B` above both have `rank: 0` in their respective `Context`. Duplicate ranks are only disallowed for two thoughts within the same `Context`.

NOTE: Circular `Paths` *are* allowed. This is possible because of the Context View, described below, which allows jumping across the [hierarchy](https://github.com/cybersemics/em/wiki/Glossary#hierarchy).

### 3.1.5. thoughtsRanked, thoughtsRankedLive, and thoughtsResolved

These are instances rather than types, but they deserve some explanation.

- **`thoughtsRanked`** - A "simple" `Path`, i.e. a `Path` with no Context Views. e.g. `a/x/y`

- **`thoughtsRankedLive`** - When the cursor thought is edited, its value changes. Due to the rendering logic, we cannot change `thoughtsRanked` during editing, as it would re-render the Thought component, messing up typing. `thoughtsRankedLive` reflects the changed value, while `thoughtsRanked` reflects the value when the Thought was first rendered. Bijay pointed out that the editable element should not re-render even if the Thought component re-renders, so long as the React key has not changed. Therefore we should be able to refactor this and consolidate `thoughtsRanked` and `thoughtsRankedLive`. Until then, we have to live with both, and if one doesn't work you may have to try the other.

- **`thoughtsResolved`** - A `Path` that may cross active Context Views. e.g. `a/x/y~/x`. This has the same type as `cursor`. It is usually built up from the `contextChain` which keeps track of multiple `Path` segments that cross Context Views. `thoughtsResolved` is usually needed for `cursor` type calculations, while `thoughtsRanked` is needed for calculations that require a Context, such as `getThoughtsRanked`.

- **`thoughtsResolvedLive`** - The live version of `thoughtsResolved`, as described above.

## 3.2. Views

### 3.2.1. Normal View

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

### 3.2.1.1. Normal View Subthoughts

One can imagine rendering thoughts in the Normal View recursively. The `Path` of each `Child` is converted to a `Context`, which is used to determine its own `Child` thoughts. This creates a nested hierarchy of thoughts.

## 3.2.2. Context View

Enter `Ctrl + Shift + S`, or click the <img width="31" alt="Screen Shot 2020-03-27 at 7 09 58 AM" src="https://user-images.githubusercontent.com/750276/77759260-0edb9480-6ffa-11ea-8656-223550ff4a3f.png"> button in the toolbar to activate the Context View on a given thought. This will show all the contexts that a thought appears in.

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

### 3.2.2.1. Context View Subthoughts

Again we can imagine rendering thoughts recursively to create a nested hierarchy. The `Child` thoughts that are generated from the list of contexts mentioned above can render their own `Child` thoughts (defaulting to Normal View). But what `Context` to use? When the parent is in Normal View, a `Path` is converted to a `Context`. When the parent, is in Context View, e.g. `['a', 'm']`, we have direct access to the `Context` not from a `Path` but from `getContexts('m')`: `[{ context: ['a'], rank: 0 }, { context: ['b'], rank: 1 }]`. We then combine the desired `Context` with the head thought to render the expected `Child` thoughts. See the following example.

NOTE: The `cursor` here is *circular*. Thus the underlying data structure allows for cycles. Not something a tree or  DAG can do!

(`~` indicates context view)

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

Where do `x` and `y` come from? They are the children of `['a', 'm']`. When the Context View of `m` is activated, and the context `['a']` is selected, it renders the children of `['a', 'm']`.

## 3.2.2.2 contextChain

When working with Context Views, it is necessary at times to switch between the full `Path` that crosses multiple Context Views (transhierarchical), and the separate `Path` segments that make it up (monohierarchical). This is the only way to get from a `Path` that crosses multiple Context Views to a single `Context`.

This more verbose and explicit representation of a transhierarchical `Path` and its different Context View boundaries is called a `contextChain`. `contextChain` is not stored in `state`, but derived from the `cursor` via `splitChain(state, cursor)`. Consider the following:

- a
  - m
    - x
- b
  - m
    - y

When `cursor` is `a/m~/b/y`, then `contextChain` is (ranks omitted for readability):

```js
[
  ['a', 'm'],
  ['b', 'y']
]
```

That is, the `cursor` consists of the initial segment `a/m`, then we enter the Context View of `m`, then `b/y`.

This allows the `cursor` to move across multiple Context Views. A more complicated example (copy and paste into **em** to test):

```
  - Books
    - Read
      - C. S. Peirce
        - Philosophical Writings
          - Three Categories
          - Philosophy of Math
          - Philosophy Logic
          - Semiotics
  - Personal
    - Influences
      - Gregory Bateson
      - Michael Polanyi
      - C. S. Peirce
  - Philosophy
    - Philosophy of Math
      - Statistical Inference
      - Probability as Potential
    - Philosophy of Science
    - Metaphysics
      - Sri Aurobindo
      - Forrest Landry
        - Potentiality
          - Probability as Potential
            - Potentiality vs Actuality
```

The `cursor` is `/Books/Read/C.S. Peirce/Philosophical Writings/Philosophy of Math~/Philosophy/Probability as Potential~/Potentiality/Potentiality vs Actuality` has two Context Views (`Philosophy of Math` and `Probability as Potential`) that are crossed, thus there are three segments in the `contextChain`:

```js
[
  ['Books', 'Read', 'C. S. Peirce', 'Philosophical Writings', 'Philosophy of Math'],
  ['Philosophy', 'Probability as Potential'],
  ['Potentiality', 'Potentiality vs Actuality'],
]
```

Other functions related to `contextChain` are:

- [chain](https://github.com/cybersemics/em/blob/dev/src/selectors/chain.ts)
- [contextChainToPath](https://github.com/cybersemics/em/blob/dev/src/util/contextChainToPath.ts)
- [lastThoughtsFromContextChain](https://github.com/cybersemics/em/blob/dev/src/selectors/lastThoughtsFromContextChain.ts)
- [splitChain](https://github.com/cybersemics/em/blob/dev/src/selectors/splitChain.ts)
- [thoughtsEditingFromChain](https://github.com/cybersemics/em/blob/dev/src/selectors/thoughtsEditingFromChain.ts)

# 4. Data Storage/Persistence

Thoughts are stored in the underlying objects `thoughtIndex` and `contextIndex`, which map hashed values to contexts and hashed contexts to values, respectively. These structures are stored in the following locations:

- state (Redux)
- local (IndexedDB via Dexie)
- remote (Firebase) [optional; if user is logged in]

The syncing logic is a bit ad hoc and in need of refactoring. Syncing is complex due to offline mode.

*See: [sync.js](https://github.com/cybersemics/em/blob/dev/src/util/sync.js)*

# 5. React/Redux Conventions

Some of these are works in progress. Exceptions must be well-justified.
 
- Fat reducers, thin action-creators. Reducers are easier to compose, test, and allow hot reloading.
- Action-creators should return an object or thunk that can be dispatched.
- Action-creators, components, reducers, and selectors should use default export.
- Action-creators, components, reducers, and selectors should have filenames that match their function name (or the function name they are typically imported as).

# 6. Metaprogramming

Metaprogramming provides the ability to alter **em**'s behavior from within **em** itself through *metaprogramming attributes*. Metaprogramming attributes begin with `=` and are hidden unless `showHiddenThoughts === true` (toggled in the toolbar). Generally an attribute will affect its parent context.

- `=hidden` The thought is only displayed when `showHiddenThoughts === true`.
- `=bullets` Hide the bullets of a context. Options: `Bullets`, `None`.
- `=children` Apply arbitrary attributes to all children. Currently only works with `=style` and `=bullets`.
    e.g. This would make `b` and `c` the color `tomato`:

    ```
    - a
      - =children
        - =style
          - color
            - tomato
      - b
      - c
    ```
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

# 7. Settings

User settings are stored as metaprogramming thoughts within `__EM__/Settings/`. See [`INITIAL_SETTINGS`](https://github.com/cybersemics/em/blob/dev/src/constants.js#L168-L269).

# 8. Schema Versions

The version of the data schema is stored in `schemaVersion`, allowing for systematic migrations. 

*See: [`SCHEMA_*` constants](https://github.com/cybersemics/em/blob/dev/src/constants.js#L81)*

# 9. Mobile Testing

Localhost can be tunneled to a public url for mobile testing purposes using ngrok. This is easy to set up but much slower than using the remote debugging functionality of browsers such as Safari.

To allow logins, the ngrok domain must be added to [Firebase Authorized Domains](https://console.firebase.google.com/u/0/project/em-proto/authentication/providers).

```sh
ngrok http 3000
```

# 10. Mobile Editing Mode

On mobile, `state.editing` is set to `true` if there is an active browser selection. When the user closes their mobile keyboard, `editing` is set to `false`. This allows the user to navigate from thought to thought without opening the keyboard. It is not used on desktop.

- To enter `editing` mode, the user taps on the cursor thought or activates a shortcut that modifies a visible thought, such as `newThought`, `clearText`, `subcategorizeOne`, etc.
- To close `editing` mode, the user closes the mobile keyboard or navigates to the ROOT context.