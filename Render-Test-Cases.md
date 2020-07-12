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