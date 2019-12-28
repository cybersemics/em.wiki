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
- `getThoughts(Context) => RankedThought[]` - Gets a list of thoughts ranked within the given context.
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