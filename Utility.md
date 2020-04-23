# DEPRECATED

> TODO: Build [documentation](https://documentation.js.org/).

# Data Types

```js
Context: String[]

Path: RankedThought[]

RankedThought: {
  lastUpdated: Timestamp,
  rank: Number,
  value: String
}

Thought: {
  contexts: ThoughtContext[],
  created: Timestamp,
  lastUpdated: Timestamp,
  value: String
}

ThoughtInContext: {
  context: Context,
  value: String,
  rank: Number
}

Timestamp: "yyyy-mm-ddT00:00:00.000Z"
```

# Common Thought Functions

Here are the most common functions for working with thoughts:

- `contextOf(Context|Path)` - Gets the context of a given path or context.
  - e.g. `assert(deepEquals(contextOf(['a', 'b', 'c']), ['a', 'b'])))`
- `equalArrays(Array, Array) => Boolean` - Returns true if the two arrays are deeply equal.
  - e.g. `assert(equalArrays(['a', 'b'], ['a', 'b']))`
- `equalPath(Path, Path) => Boolean` - Returns true if the two paths have thoughts with equal `value` and `rank`. Ignores other properties like `lastUpdated`.
  - e.g. 
    ```js
    assert(equalPath([
      { value: 'a', rank: 0, z: 0 },
      { value: 'b', rank: 1, z: 1 }, 
      { value: 'c', rank: 2, z: 2 }
    ], [
      { value: 'a', rank: 0, z: 3 },
      { value: 'b', rank: 1, z: 4 }, 
      { value: 'c', rank: 2, z: 5 }
    ]))
    ```
- `equalThoughtRanked(RankedThought, RankedThought) => Boolean` - Returns true if the `value` and `rank` of the given thoughts match.
- `getThought(String) => Thought` - Gets the thought for the given value. Not 1-to-1; i.e. "Dog" and "dog" and "dogs" all map to the same thought object.
- `getThoughtsRanked(Context) => RankedThought[]` - Gets a list of thoughts ranked within the given context.
- `head(Path|Context) => RankedThought|String` - Gets the thought at the head of the given path OR Gets the value at the head of the given context. Also see: `headValue` and `headRank`.
  - e.g. `head(['a', 'b', 'c']) === 'c'`
- `pathToContext(path: Path) => Context` - Converts a path to a context.
  - e.g. 
    ```js
    assert(deepEquals(
      pathToContext([
        { value: 'a', rank: 0 },
        { value: 'b', rank: 1 }, 
        { value: 'c', rank: 2 }
      ],
      ['a', 'b', 'c']
    ))
    ```

# Reference

*Last updated: December 28th, 2019*

```js
/** Returns a new thought plus the given context. Does not add duplicates. */
addContext: (thought, context, rank) => {...}

/** Create a new thought, merging collisions. */
addThought: ({ thoughtIndex = store.getState().thoughtIndex, value, rank, context }) => {...}

/** Returns a subset of thoughts from the start to the given thought (inclusive) */
ancestors: (thoughtsRanked, thoughtRanked) => {...}

/* Allows a focus to be set asynchronously on mobile */
AsyncFocus: () => {...}

/* singleton AsyncFocus instance */
asyncFocus

/** Returns true if over half of the context's children are long enough to count as prose. */
autoProse: (
  context, 
  thoughtIndex = store.getState().thoughtIndex, 
  contextIndex = store.getState.contextIndex, 
  { childrenForced } = {}
) => {...}

canShowModal: (id, state = store ? store.getState() : null) => {...}

/** Merges thoughts into a context chain, removing the overlapping head */
chain: (contextChain, thoughtsRanked, thoughtIndex = store.getState().thoughtIndex) => {...}

compareByRank: () => {...}

/** Convert a single url component to an thought */
componentToThought: component => {...}

/** Renders a list of thoughts as a sentence. */
conjunction: thoughts => {...}

/** join the segments of a context chain, eliminating the overlap, and return the resulting thoughtsRanked */
contextChainToPath: contextChain => {...}

/** Gets the context of a context */
contextOf: context => {...}

/** Moves the cursor up one level. */
cursorBack: () => {...}

cursorForward: () => {...}

dataIntegrityCheck: path => {...}

decodeCharacterEntities: s => {...}

/**
 * parses the thoughts from the url
 * @return { thoughts, contextViews }
 */
decodeThoughtsUrl: (pathname, thoughtIndex) => {...}

deleteThought: () => {...}

/** Returns the editable DOM node of the given thoughts */
editableNode: thoughtsRanked => {...}

ellipsize: s => {...}

/** Equality for lists of lists. */
equalArrays: (a, b) => {...}

/** Compares two thoughtsRanked arrays using { value, rank } as identity and ignoring other properties. */
equalPath: (a, b) => {...}

/** Compares two thought objects using { value, rank } as identity and ignoring other properties. */
equalThoughtRanked: (a, b) => {...}

/** Make a string safe to instantiate a RegExp */
escapeRegExp: s => {...}

/* Replaces characters that are invalid in document.querySelector with their respective character codes */
escapeSelector: s => {...}

/** Returns true if the head of the given context exists in the thoughtIndex */
exists: (value, thoughtIndex = store.getState().thoughtIndex) => {...}

/** Exits the search or code view, or move the cursor back, whichever is first. */
exit: () => {...}

expandThoughts: (path, thoughtIndex, contextIndex, contextViews = {}, contextChain = [], depth = 0) => {...}

flatten: list => {...}

flatMap: (list, f) => {...}

flatten: list => {...}

/** Adds commas to a number */
formatNumber: n => {...}

/** Returns a list of unique contexts that the given thought is a member of. */
getContexts: (value, thoughtIndex = store.getState().thoughtIndex) => {...}

getContextsSortedAndRanked: (value, thoughtIndex = store.getState().thoughtIndex) => {...}

/** Generates a flat list of all descendants */
getDescendants: (thoughtsRanked, recur/* INTERNAL */) => {...}

/** Gets the next rank at the end of a list. */
getNextRank: (thoughtsRanked, thoughtIndex, contextIndex) => {...}

/** Gets a rank that comes before all thoughts in a context. */
getPrevRank: (thoughtsRanked, thoughtIndex, contextIndex) => {...}

/** Gets a new rank after the given thought in a list but before the following thought. */
getRankAfter: thoughtsRanked => {...}

/** Gets a new rank before the given thought in a list but after the previous thought. */
getRankBefore: thoughtsRanked => {...}

/** Returns an array of { text, numContexts, charIndex } objects consisting of the largest contiguous linked 
    or unlinked lexia within the given text.
 * @param text Thought text.
 * @param numWords Maximum number of words in a subphrase
*/
getSubthoughts: (text, numWords, { thoughtIndex = store.getState().thoughtIndex } = {}) => {...}

getThought: (value, thoughtIndex = store.getState().thoughtIndex) => {...}

/** Generates children with their ranking. */
getThoughts: (context, thoughtIndex, contextIndex) => {...}

/** Encode the thoughts (and optionally rank) as a string for use in a className. */
hashContext: (thoughts, rank) => {...}

/** Encodes thoughts array into a URL. */
hashContextUrl: (thoughts, { contextViews } = {}) => {...}

/** Generate a hash of a thought with the following transformations:
  - case-insensitive
  - ignore punctuation & whitespace (when there is other text)
  - ignore emojis (when there is other text)
  - singularize
  - murmurhash to prevent large keys (Firebase limitation)
*/
hashThought: value => {...}

/** gets the signifying label of the given context.
  Declare using traditional function syntax so it is hoisted
*/
head: thoughts => {...}

headRank: thoughtsRanked => {...}

headValue: thoughtsRanked => {...}

/* Navigates home and resets the scroll position */
home: () => {...}

/** Imports the given text or html into the given thoughts */
importText: (thoughtsRanked, inputText) => {...}

initEvents: () => {...}

initialState: () => {...}

/** Returns true if thoughtsA comes immediately before thoughtsB
    Assumes they have the same context.
*/
isBefore: (thoughtsRankedA, thoughtsRankedB) => {...}

/** Return true if the context view is active for the given key, including selected subthoughts */
isContextViewActive: (context, { state } = {}) => {...}

isElementHiddenByAutoFocus: el => {...}

/** Returns true if the given element is visibly within the viewport */
isElementInViewport: el => {...}

/* Checks if string contains html elements */
isHTML: s => {...}

/** Returns true if the thoughts or thoughtsRanked is the root thought. */
isRoot: thoughts => {...}

/** Returns true if the tutorial is active. */
isTutorial: () => {...}

/* Checks if string contains URL */
isURL: s => {...}

/** Join a list of strings with "," and insert the given conjunction (default: 'and') before the last string. */
joinConjunction: (arr, conjunction = 'and') => {...}

/** Generates thoughtsRanked from the last segment of a context chain */
lastThoughtsFromContextChain: (contextChain, state = store.getState()) => {...}

loadLocalState: async () => {...}

login: () => {...}

logout: () => {...}

/** Guarded toLowercase */
lower: x => {...}

makeCompareByProp: key => {...}

modalCleanup: () => {...}

/** Returns a new thought that has been moved either between contexts or within a context (i.e. changed rank) */
moveThought: (thought, oldContext, newContext, oldRank, newRank) => {...}

/** Adds a new thought to the cursor.
 * @param offset The focusOffset of the selection in the new thought. Defaults to end.
*/
newThought: ({ at, insertNewSubthought, insertBefore, value = '', offset } = {}) => {...}

/** Gets the editable node immediately after the node of the given path. */
nextEditable: path => {...}

/** Gets thoughts's next sibling with its rank. */
nextSibling: (value, context, rank) => {...}

/** Returns a shallow copy of an object with all keys that do not have a falsey value */
notFalse: o => {...}

/** Returns a shallow copy of an object with all keys that do not have a value of null or undefined */
notNull: o => {...}

/** Returns the opposite direction of the given direction l/r/d/u */
oppositeDirection: dir => {...}

/** Converts paths [{ value, rank }, ...] to contexts [key, ...]. */
pathToContext: thoughts => {...}

/** Returns a function that calls the given function once then returns the same result forever */
perma: f => {...}

/** Gets the editable node immediately before the node of the given path. */
prevEditable: path => {...}

/** Gets a context's previous sibling with its rank.
  @param context   context or path
*/
prevSibling: (value, context, rank) => {...}

/** Ranks the thoughts from their rank in their context. */
rankThoughtsFirstMatch: (pathUnranked, { state = store.getState() } = {}) => {...}

/** Ranks the thoughts from 0 to n. */
rankThoughtsSequential: thoughts => {...}
/** Reduces an object to another object constructed from all the key-value pairs that the reducer f returns.
 * @param obj    An object.
 * @param f      (key, value) => { ... }
*/
reduceObj: (obj, f) => {...}

/** Returns a new thought less the given context. */
removeContext: (thought, context, rank) => {...}

/** Restores cursor to its position before search. */
restoreCursorBeforeSearch: () => {...}

/** Restores the selection to a given editable thought and then dispatches setCursor. */
restoreSelection: (thoughtsRanked, { offset, cursorHistoryClear, done } = {}) => {...}

/** Get the contextOf of thoughts or [ROOT_TOKEN] if there are none */
rootedContextOf: thoughts => {...}

/** Returns the direction resulting from a 90 degree clockwise rotation. */
rotateClockwise: dir => {...}

/** Replace deprecated built-in */
scrollIntoViewIfNeeded: (el, options) => {...}

selectNextEditable: currentNode => {...}

selectPrevEditable: currentNode => {...}

spellNumber: n => {...}

splice: (arr, start, deleteCount, ...thoughts) => {...}

/**
 * Splits a path into a contextChain based on contextViews.
 * @example (shown without ranks): splitChain(['A', 'B', 'A'], { B: true }) === [['A', 'B'], ['A']]
 */
splitChain: (path, { state = store.getState() } = {}) => {...}

/** Strip HTML tags, convert nbsp to normal spaces, and trim. */
strip: html => {...}

stripPunctuation: text => {...}

subsetThoughts: (superset, subset) => {...}

/** Sums the length of all thoughts in the list of thoughts. */
sumSubthoughtsLength: children => {...}

/** Saves thoughtIndex to state, localStorage, and Firebase. */
sync: (
  thoughtIndexUpdates = {}, 
  contextIndexUpdates = {}, 
  { local = true, remote = true, state = true, forceRender, updates, callback } = {}
) => {...}

/** prepends thoughtIndex and contextIndex keys for syncing to Firebase */
syncRemote: (thoughtIndexUpdates = {}, contextIndexUpdates = {}, updates = {}, callback) => {...}

/** Gets the ranked thoughts that are being edited from a context chain. */
thoughtsEditingFromChain: (path, contextViews) => {...}

timestamp: () => {...}

unroot: thoughts => {...}

/** Set the url and history to the given thoughts */
updateUrlHistory: (
  thoughtsRanked = RANKED_ROOT, 
  { replace, thoughtIndex = store.getState().thoughtIndex, contextViews } = {}
) => {...}

/** Updates local state with newly authenticated user. */
userAuthenticated: async (user) => {...}
```