## Context

```js
Context: String[]
```

A *context* is an unranked combination of thoughts, e.g. the URL `/Work/Todo/Code` represents a thought "Code" in the context `[ "Work", "Todo" ]`. While currently stored in **em** as an array, the intention is that the order does not matter.

## ContextChain

```js
ContextChain: Context[]
```

The context chain is the *worst* part of the codebase, I will tell you up front! The contextChain is an array of paths that represents jumps through the context view.  For example say I am looking at the context view of thought "Todo" in context `["Work"]` and then click on a different context that "Todo" is within: "Groceries". Then the contextChain will be `[["Work", "Todo"], ["Groceries", "Todo"]]`. This is the only way to know the true sequence of thoughts and contexts of a path. Thus the context chain is used in conjunction within a given path (such as the cursor) to recreate the sequence of thoughts and context views that the user navigated through.

## Cursor

`state.cursor` is a `Path` that represents the thought currently being edited. Visually it is indicated by a larger gray bullet that surrounds the normal bullet. Almost all shortcuts operate on or relative to the cursor thought.

## Hierarchy

The hierarchy of thoughts is created by rendering recursive lists of thoughts based on their contextual adjacency. 
 The home screen shows all the thoughts in the root context. When a thought is tapped, the path of the thought is converted to a context. Each thought within the given context is rendered as a nested list. e.g. When the thought "Work" in the root context is tapped, all thoughts within the context `[ROOT, "Work"]` are rendered as subthoughts (nested, or indented, beneath "Work". When the thought "Todo" in the `[ROOT, "Work"]` context is tapped, all thoughts within the context `[ROOT, "Work", "Todo"]` are rendered as subthoughts, and so on. The effect is a hierarchy, or tree, structure, where the underlying data structure is a graph, or network, of thoughts.

## Path

```
Path: RankedThought[]
```

A *path* is a sequence of thoughts that represents the user's navigation from one thought to another. Therefore each thought in a path has a rank, e.g. `[{ value: "Work", rank: 3 }, { value: "Todo", rank: 7 }]` because it represents that thought in a specific context. 

The full context of a thought within a path is currently reconstructed assuming that adjacent thoughts have a parent-child relationship within the hierarchy. This hierarchy however is disrupted by the Context View which allows one to view all contexts of a thought (instead of all thoughts within a context, which is the normal parent-child relationship). From the Context View the user can jump to other places in the hierarchy.

## Rank

```js
Rank: Number
```

The rank is the ordering of each thought within a given context, i.e. manual sorting. Thoughts within a context always have a rank so that they can be rendered in the correct order. The same thought may exist in many contexts and may have a different rank in one context than another. 

Ranks are merely comparable and may be negative. There is no guarantee about the starting point or range of ranks within a context.

## RankedThought

```js
RankedThought: {
  lastUpdated: Timestamp,
  rank: Number,
  value: String
}
```

## Thought

```js
Thought: {
  contexts: ThoughtContext[],
  created: Timestamp,
  lastUpdated: Timestamp,
  value: String
}
```

A thought is the most basic unit in **em**. Thoughts are entered by the user into nested, bulleted lists. The *value* of a thought is its text, e.g. the value of a thought My Projects is the string of characters "My Projects".

## ThoughtContext

```js
ThoughtContext: {
  context: Context,
  rank: Number
}
```

## Timestamp

```js
Timestamp: "yyyy-mm-ddT00:00:00.000Z"
```

---

- subthought
- parent, child, sibling, uncle, ancestor, descendant, etc
- cursor
- selection
- thoughtIndex
- contextIndex
- edit mode