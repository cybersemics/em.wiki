**em** is a new project so documentation is limited. 

- [Glossary](https://github.com/cybersemics/em/wiki/Glossary) - List of terms and definitions.
- [Utility](https://github.com/cybersemics/em/wiki/Utility) - Guide to common data types and utility functions.

## Understanding the Data Model

Although **em** is rendered as a [hierarchy](https://github.com/cybersemics/em/wiki/Glossary#hierarchy), the basic data structure is a *graph* rather than a *tree*. Edges connect [thoughts](https://github.com/cybersemics/em/wiki/Glossary#thought) and [contexts](https://github.com/cybersemics/em/wiki/Glossary#context). The main difference from a tree is that nodes may have multiple parents, or in **em** terminology, *thoughts* may appear in many *contexts* (just as *contexts* can contain many *thoughts*).

e.g. The *thought* with *value* `'x'` appears in *contexts* `['A', 'B']` and `['C']`:

> - A
>   - B
>     - x
> - C
>   - x

[Paths](https://github.com/cybersemics/em/wiki/Glossary#path) are primarily used in relation to the *cursor*. There are infinitely many *paths* to a *thought*, since the context view allows jumping across the [hierarchy](https://github.com/cybersemics/em/wiki/Glossary#hierarchy) and circular *paths* are allowed. Generally paths are converted into *contexts* to do anything useful.

Given the string *value* of a *thought*, you can get a *Thought* object that contains a list of its *contexts* using `getThought`.

Given a *context*, you can get its thoughts using `getThoughts`.

See [Glossary](https://github.com/cybersemics/em/wiki/Glossary) and [Utility](https://github.com/cybersemics/em/wiki/Utility) for more details.