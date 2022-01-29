## Cursor

`setCursor` sets `state.cursor`, which is rendered as a larger, dark gray circle around the bullet. Only one thought can have the cursor and all shortcuts operate on the cursor thought. `setCursor` does not actively call `selection.set`, although it does maintain some state for the position of the caret in `caretOffset`.

## Caret / Browser Selection

Caret position is set by `selection.set`. Each Editable component checks if the caret should be active on that thought when it is rendered. This involves a [large number of checks](https://github.com/cybersemics/em/blob/8962a674749b0be57449af83a44573d533dff473/src/components/Editable.tsx#L395-L417) related to edit mode on mobile, drag-and-drop, etc. 