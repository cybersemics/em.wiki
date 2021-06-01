# Caret

## Desktop

1. Set selection on click from null cursor
2. Set selection on cursorDown from null cursor
3. Set selection clicking on empty space

## Mobile

### Automated

- Enter edit mode ([#1208](https://github.com/cybersemics/em/issues/1208))
- Preserve editing: true ([#1209](https://github.com/cybersemics/em/issues/1209))
- Preserve editing: false ([#1210](https://github.com/cybersemics/em/issues/1210))
- No uncle loop ([#908](https://github.com/cybersemics/em/issues/908))
- Tap hidden root thought ([#1029](https://github.com/cybersemics/em/issues/1029))
- Tap hidden uncle ([#1128-1](https://github.com/cybersemics/em/pull/1128#pullrequestreview-654800218))
- Tap empty Content ([#1128-2](https://github.com/cybersemics/em/pull/1128#pullrequestreview-656073834))
- Scroll ([#1054](https://github.com/cybersemics/em/issues/1054))
- Swipe over cursor ([#1029-1](https://github.com/cybersemics/em/issues/1029#issuecomment-839718995))
- Swipe over hidden thought ([#1147](https://github.com/cybersemics/em/issues/1147))

### Manual

- Preserve editing on switch app ([#940](https://github.com/cybersemics/em/issues/940))
- Preserve editing clicking on child edge ([#946](https://github.com/cybersemics/em/issues/946))
- Auto-Capitalization on Enter ([#999](https://github.com/cybersemics/em/issues/999))

# Render

These are informal tests cases that can be used to confirm render and animations are working correctly.

In general `enter` and `leave` should be tested on each. 

## Test Cases

1. New Thought
1. New Subthought
1. Move Thought Up/Down
1. Indent/Outdent
1. SubcategorizeOne/All
1. Toggle Pin Children
1. Basic Navigation


    ```
    - x
      - y
        - z
          - r
            - o
        - m
          - o
        - n
    ```

1. Word Wrap

    ```
    - a
      - This is a long thought that after enough typing will break into multiple lines.
      - forcebreakkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkk
      - c
    ```

1. Toggle Table View

    ```
    - a
      - =view
        - Table
      - b
        - b1
      - c
        - c1
    ```

1. Table View - Column 2 Descendants

    ```
    - a
      - =view
        - Table
      - c
        - c1
          - c2
            - c3
    ```

1. Table View - Vertical Alignment

    ```
    - a
      - =view
        - Table
      - b
        - b1
        - b2
        - b3
      - c
        - c1
        - c2
        - c3
    ```

    ```
    - a
      - =view
        - Table
      - b
        - This is a long thought that after enough typing will break into multiple lines.
      - c
        - c1
    ```

    ```
    - a
      - =view
        - Table
      - This is a long thought that after enough typing will break into multiple lines.
        - b1
        - b2
      - c
        - c1
    ```

    ```
    - a
      - =view
        - Table
      - This is a long thought that after enough typing will break into multiple lines.
        - b1
        - b2
      - c
        - c1
    ```

1. Expand/collapse large number of thoughts at once

    ```
    - one
      - =pinChildren
        - true
      - a
        - =view
          - Table
        - c
          - c1
            - c2
              - c3
                - c4
        - This is a long thought that after enough typing will break into multiple lines.
          - b1
          - b2
        - oof
          - woof
      - x
        - =pinChildren
          - true
        - y
          - y1
        - z
    ```

1. Nested Tables

    ```
    - a
      - =view
        - Table
      - b
        - =view
          - Table
        - b1
          - x
        - b2
          - y
    ```