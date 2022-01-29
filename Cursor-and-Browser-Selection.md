## Cursor

The cursor is a dark gray circle surrounding the bullet of the active thought. It is stored as a `Path` in `state.cursor`. Only one thought can have the cursor at a time. All shortcuts operate on the cursor thought or its children, so it serves as the main point of interaction for the user while editing. The cursor is **not** the browser selection (see below), however the cursor thought contains the browser selection (caret) while editing.

![image](https://user-images.githubusercontent.com/750276/151666504-8548ed98-515c-4894-856a-994af38203e0.png)

You can call `setCursor` to set `state.cursor`. `setCursor` does not set the browser selection, although it does maintain some state for the position of the caret in `caretOffset`.

## Caret / Browser Selection

The caret is the native browser selection, i.e. `window.getSelection()`. We use the name "caret" because it is shorter, and is distinguishable from "cursor". Unless otherwise specified, the caret refers to a browser selection that is collapsed, i.e. no text is selected.

Caret position is set by `selection.set(...)`. This is typically handled automatically by the `Editable` component. Each `Editable` instance checks if the caret should be active on that thought when it is rendered. That is, it maintains the browser selection even when thoughts are re-rendered during navigation. There are [other checks](https://github.com/cybersemics/em/blob/8962a674749b0be57449af83a44573d533dff473/src/components/Editable.tsx#L395-L417) related to edit mode on mobile, drag-and-drop, etc. 

### Desktop

On desktop, the caret is always on the cursor thought. 

### Mobile

On mobile, the caret is only set when in edit mode. Otherwise the `cursor` changes without any browser selection. This allows the user to navigate thoughts without opening the virtual keyboard. Edit mode is stored in `state.editing`. When the user closes their mobile keyboard, `state.editing` is set to false.

- To enter `editing` mode, the user taps on the *cursor* thought or activates a shortcut that modifies a visible thought, such as `newThought`, `clearText`, `subcategorizeOne`, etc.
- Tapping on a non-cursor thought while not in edit mode will not activate edit mode.
- To close `editing` mode, the user closes the virtual keyboard or navigates to the root.