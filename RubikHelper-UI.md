## Table of contents

- [Overview](#overview)
- [Scramble Panel](#scramble-panel)
- [Solve Panel](#solve-panel)
- [Explain Panel](#explain-panel)
- [Highlight Panel](#highlight-panel)
- [Setup Panel](#setup-panel)

## Overview

## Scramble Panel
![Scramble Panel](images/ui/panel-scramble.png)

- The user can use this tab to scramble the cube using the keyboard or the interface buttons: it's case insensitive, so typing `f` or `F` will get the same result.
- Click on **execute** button to see the cube scrambled with the given sequence.
- The user can also use parenthesis for grouping moves and then close the group with `)i` to invert, `)'` to make it negative or `)m` to mirror it (inverse rotation while swapping `L` with `R` and viceversa).
- Also use parenthesis to execute N times that group (eg. `(M'U)4 (MU)4`).
- Use square brackets to write down a piece and obtaining the setup pattern (or the full pattern for pieces that don't have the setup/unsetup, like `DRB`).

Note: to write a negative rotation (counterclockwise) use `i`, `'`, or `-` (eg. `F'` , `Fi` , `F-` are the same, just like `F` and `F+`).

some examples:
- scramble: `[dr] d'b (lu)' u2 (r'bu)4 [ulb]`
- scramble: `( (R U [BR])m )i F [LB] (F' [BL])'`
- `UF`: `(U2 M')2`
- `FR`: `URU'`
- `BR`: `([FR])i`
- `RU`: `x' ([BR])'`  
so, the full `RU` pattern is: `x' ([BR])' M2 (x' ([BR])')i`  
or, more easily: `[RU] M2 ([RU])i`

## Solve Panel
![Solve Panel](images/ui/panel-solve.png)

- Here the user can see the button **get pattern** which evaluate the scrambled cube and get the **M2R2 sequence** to solve it.
- Click on the **execute** button in this tab to watch it solve the cube!
- The **replay** feature currently allows the user to re-scramble the cube in order to execute the solve process once again.
- This tab accepts only pieces or faces comma separated (eg. `RF,UR,LD,R-,B2,FUR,BLD`).
- For each piece written here, it expands its pattern as full (ie. including `Setup, M2/R2, Unsetup`)

## Explain Panel
![Explain Panel](images/ui/panel-explain.png)

## Highlight Panel
![Highlight Panel](images/ui/panel-highlight.png)

This tab has teaching purposes only: it helps the user to identify pieces of the cube.

## Setup Panel
![Setup Panel](images/ui/panel-setup.png)

- Here the user can click on **edit cube** to setup the cube like a real one, so the tool can help the user to solve his own cube.
- Click on **show back faces** to hide `F`,`R`,`U` faces and see only `L`,`B`,`D` back-faces (from the inside).
- Click on **get image** to save the cube state as an image (use the browser's "save as.." command).
- The user can also choose the color for each cube's face to match the real cube (it could have colors not compliant with the original Rubik).


