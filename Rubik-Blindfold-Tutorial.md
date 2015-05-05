## Table of contents

- [Notation](#notation)
    - [Faces and Slices](#faces-and-slices)
    - [Pieces](#pieces)
    - [Moves](#moves)
- [Introduction](#introduction)
    - [How the blindfold method works (basis)](#how-the-blindfold-method-works-basis)
    - [How M2R2 works (basis)](#how-m2r2-works-basis)
    - [What are "buffer" pieces and what's their purpose](#what-are-buffer-pieces-and-whats-their-purpose)
    - [Before starting](#before-starting)
- [Orient pieces](#orient-pieces)
    - [Edges orientation](#edges-orientation)
    - [Corners orientation](#corners-orientation)
- [Permute pieces](#permute-pieces)
    - [Edges permutation](#edges-permutation)
    - [Corners permutation](#corners-permutation)
- [Orient and Permute Pieces](#orient-and-permute-pieces)
    - [Edges orientation and permutation](#edges-orientation-and-permutation)
    - [Corners orientation and permutation](#corners-orientation-and-permutation)
- [Parity](#parity)
- [Exercises](#exercises)
- [Credits](#credits)

## Notation

### Faces and Slices
- faces: **F**ront, **B**ack, **U**p, **D**own, **L**eft, **R**ight
- slices: **M**edian, **E**quator, **S**tanding

| Front | Up | Right |
| --- | --- | --- |
| ![Front](images/cube/small/face-f.png) | ![Up](images/cube/small/face-u.png) | ![Right](images/cube/small/face-r.png) |

| Back | Down | Left |
| --- | --- | --- |
|![Back](images/cube/small/face-b.png) | ![Down](images/cube/small/face-d.png) | ![Left](images/cube/small/face-l.png) |

| Median | Equator | Standing |
| --- | --- | --- |
| ![Median](images/cube/small/slice-m.png) | ![Equator](images/cube/small/slice-e.png) | ![Standing](images/cube/small/slice-s.png) |

### Pieces
- centers (1 color), edges (2 colors), corners (3 colors)  
there is a specific criteria in order to check a correctly oriented piece (for [edges](#edges-orientation) and [corners](#corners-orientation))
- to determine a piece's name:
    - edges: read stickers colors starting from the one in position `U`, `D`, `F` or `B`  
eg. `FR`, `BL`, `UL`, `DF`, `UB`, ... are correctly oriented
    - corners: read stickers colors starting from the one in position `U` or `D` and go on clockwise  
eg. `UFL`, `URF`, `ULB`, `DLF`, `DRB`, ... are correctly oriented  
however `LUF` should be oriented counterclockwise and `FLU` should be oriented clockwise
- to get practice, place your thumb on the first sticker, your index finger on the second one and the middle finger on the third: this way you'll read colors clockwise
- note: the same notation is used to indicate a cube's position, not concerning colors 

| Centers | Edges | Corners |
| --- | --- | --- |
| ![Centers](images/cube/small/centers.png) | ![Edges](images/cube/small/edges.png) | ![Corners](images/cube/small/corners.png) |

### Moves
- there are many ways to write down a sequence of moves (or _pattern_), but the most commonly used is the ["Singmaster notation"](http://en.wikipedia.org/wiki/Rubik%27s_Cube#Move_notation)
- to represent a clockwise rotation is used just the face name (`F`, `R`, `U`, ...)
- to represent a counterclockwise rotation is used the face name followed by a `'` (prime sign) or `i` (`F'`, `R'`, `U'`, ... or `Fi`, `Ri`, `Ui`, ...)
- the full cube rotation is specified with the rotation axis in lower case (`x`, `y`, `z`)
- after the cube rotation, faces names won't matches anymore their original colors
    - note: after executing `x'`, face `B` became `U`, face `U` became `F` and so on
- eventually lower case letters can be used (`f`, `r'`, `ui`, ...)
    - this is intended for specify the face and all other layers until the M-slice
    - eg. for a 3x3 cube, `r'` = `R'M` = `x'L'`
    - lower case letters are mostly used referring to bigger cubes (4x4, 5x5, ...) where, for instance, `r` means `R` face rotation along with all other layers between `R` and `M` (latter not included)
- keep in mind these comparisons when thinking about face/slice/cube rotations
    - `M` = `L`
    - `x` = `R`
    - `y` and `E` = `U`
    - `z` and `S` = `F`
- in this guide is used the Singmaster notation (referenced as **SM**) along with the one used by the [RubikHelper](http://fabiodimonte.github.io/RubikHelper/) tool (referenced as **RH**)
    - the RubikHelper notation use the same as Singmaster for simple rotations
    - uses parenthesis for grouping
    - uses `'` (prime) for negative a move or a group
    - uses `i` for invert a group (goes backward inverting rotation for every single move)
    - uses `m` letter for mirror a group on M-slice (swap `R` with `L` and back inverting rotations)
    - uses Numbers to multiply a group
    - uses square brackets for a single Piece Setup
    - eg:  
`FR'U r` = `FR'U RM'`  
`(FR'U r)` = `FR'U RM'`  
`(FR'U r)i` = `MR' U'RF'`  
`(FR'U r)m` = `F'LU' L'M`  
`(FR'U r)2` = `FR'U RM' FR'U RM'`  
`[FR]` = `URU'`  
`[BR]` = `([FR])i` = `UR'U'`

Please note that RubikHelper threats lower case letters as upper case (face rotations).

## Introduction

### How the blindfold method works (basis)
- this method allows to solve the cube without rotate it, as other methods do ([“beginners”](http://www.youcandothecube.com/secret-unlocked/solution-stage-one.aspx), [Fridrich](http://en.wikipedia.org/wiki/CFOP_Method), ...), and placing on piece at a time keeping the rest of the cube unmodified.
- this way is possible to memorize the full sequence of pieces in order to solve the whole cube
- convention wants to have the cube facing the red face on position `F` and the yellow one on position `U` (so  `L`=blue, `R`=green, `B`=orange, `D`=white)

![Cube colors](images/cube/small/cube-colors.png)

### How M2R2 works (basis)
- all permutation patterns for edges and corners of `L` and `R` faces are composed this way:  
Setup -> M2 or R2 -> UnSetup
- every single piece have a Setup move
- the Unsetup move is the exact inverse of its Setup move  
eg. U’LU -> M2 -> U’L’U
- every permutation pattern includes `M2` or `R2` move, this way it needs 2 patterns to be executed in order to have the cube exactly the same it was before concerning pieces not interested in the patterns  
eg. after executing `FR` and `FL` the cube is the same as before, except pieces `FR` and `FL`

### What are "buffer" pieces and what's their purpose
- pieces in position `DF` (edge) and `DFR` (corner) are named _*buffer*_
- M2R2 method foresee the permutation of one piece at a time from _buffer_ position to _"target"_ position (the correct one)
- the buffer piece will be swapped with the one in target position at every permutation
- the Setup move swap the piece in the _target_ position with the one opposite to _buffer_ (`UB` and `UBR`)
- when the second piece of a couple of permutations is the _buffer_ piece and every other piece of the same kind (edges or corners) are in their respective _target_ position (excluded the piece opposed to _buffer_), then is the case of [Parity](#parity) (about 50% of solving processes)

### Before starting
- get familiarity with pieces and moves naming starting with a solved cube
- try to execute each following pattern twice (first time to understand its purpose, second one to get the cube back to initial state)
- given this method places 2 pieces at a time, in order to permutate pieces on `M` slice (edges) or `R` face (corners) keep in mind their target position for in the second permutation `M` or `R` will be rotated by 180°
    - eg. edges:  
if the first of 2 pieces to be permutated is `UF`, execute pattern `UF`  
if `UF` is the second one (and so `M` is rotated), execute the opposite pattern (that is `DB`)
    - eg. corners:  
if the first of 2 pieces to be permutated is `URF`, execute pattern `URF`  
if `URF` is the second one (and so `R` is rotated), execute the opposite pattern (that is `DRB`)

## Orient pieces

### Edges orientation
(1 common use pattern, 2 rare patterns)

- Evaluate which edges need to be oriented
    - check every piece's colors and their positions on its faces
    - on faces `U`, `D`, `F` and `B` there shouldn't be `L` colors and neither `R`'s
    - edges that need to be oriented are always in pairs (can be 2, 4, 6, ...)
- following first 2 patterns will orient 2 or 4 edges on `U` face
- other patterns orient 6 edges in total: 4 edges on `U` face plus other 2 edges (1 on `D` and the other on `L` or `R` face)
- apply Setup/Unsetup logic to bring on the `U` face all edges that need orientation (this can include eventually the full cube rotation)

| pieces | name | RH | SM |
| --- | --- | --- | --- |
| ![Orient 2 edges](images/cube/tiny/o2e.png) | `O2U` | `(M'U)3 U (MU)3 U` | `M'U M'U M'U2 MU MU MU2` |
| ![Orient 4 edges](images/cube/tiny/o4e.png) | `O4U` | `(M'U)4 (MU)4` | `M'U M'U M'U M'U MU MU MU MU` |
| ![Orient 6 edges and L](images/cube/tiny/o6l.png) | `O6L` | `(R'FRU)5` | `R'FRU R'FRU R'FRU R'FRU R'FRU` |
| ![Orient 6 edges and R](images/cube/tiny/o6r.png) | `O6R` | `(LF'L'U')5` | `LF'L'U' LF'L'U' LF'L'U' LF'L'U' LF'L'U'` |

> Notes:  
> If the 2 or 4 edges that need to be oriented are all on a different face (one from `M` layer), using RubikHelper you can directly reference the correct pattern changing the last letter with the involved face:  
> eg.  
> if all edges are on `D` face then execute `O2D` or `O4D`  
> if all edges are on `F` face then execute `O2F` or `O4F`  
> and so on.

### Corners orientation
(4 patterns)

- Evaluate which edges need to be oriented
    - check every piece's colors and their positions on its faces
    - on faces `U` and `D` there should be only those colors (`U` or `D`)
    - corners that need to be oriented can be 2 or 3 (or multiples of)
    - if 2 corners need to be oriented, then they'll have **inverse** orientation
    - if 3 corners need to be oriented, then they'll have **the same** orientation
- following patterns will orient the corner in `UFL` position
- apply Setup/Unsetup logic to bring on the `L` face all corners that need orientation (this can include eventually the full cube rotation)
- in order to orient 2 or 3 corners, execute the right pattern and rotate `L` face to swap pieces

Notes:
- in every pattern couple, one is the inverse of the other
- if the corner in `UFL` needs a clockwise orientation, start with the pattern with `R` clockwise (and viceversa)

#### 2 corner orientation
| pieces | name | RH | SM |
| --- | --- | --- | --- |
| ![2 Corners Orientation](images/cube/tiny/corner-UFL.png) | `CW2` (_clockwise_) | `(U'RU) R' (U'RU)` | `U'RU R' U'RU` |
| ![2 Corners Orientation](images/cube/tiny/corner-UFL.png) | `CC2` (_counterclockwise_) | `([CW2])i` | `U'R'U R U'R'U` |

#### 3 corners orientation
| pieces | name | RH | SM |
| --- | --- | --- | --- |
| ![3 Corners Orientation](images/cube/tiny/corner-UFL.png) | `CW3` (_clockwise_) | `((UR)' UR)2` | `U'R' UR U'R' UR` |
| ![3 Corners Orientation](images/cube/tiny/corner-UFL.png) | `CC3` (_counterclockwise_) | `([CW3])i` | `R'U' RU R'U' RU` |

## Permute pieces

### Edges permutation
(10 patterns)

#### R face edges permutation
Note: all patterns for `R` face have the first `U` move clockwise

| piece | name | RH Setup | RH full | SM full |
| --- | --- | --- | --- | --- |
| ![Edge UR](images/cube/tiny/edge-UR.png) | `UR` | `(R'U RU')` | `[UR] M2 ([UR])i` | `R'URU'  M2  UR'U'R` |
| ![Edge FR](images/cube/tiny/edge-FR.png) | `FR` | `(U R U')` | `[FR] M2 ([FR])i` | `URU'    M2  UR'U'` |
| ![Edge DR](images/cube/tiny/edge-DR.png) | `DR` | `(U R2 U')` | `[DR] M2 ([DR])i` | `UR2U'   M2  UR2U'` |
| ![Edge BR](images/cube/tiny/edge-BR.png) | `BR` | `([FR])i` | `[BR] M2 ([BR])i` | `UR'U'   M2  URU'` |

#### L face edges permutation
Note: all patterns for `L` face have the first `U` move counterclockwise

| piece | name | RH Setup | RH full | SM full |
| --- | --- | --- | --- | --- |
| ![Edge UL](images/cube/tiny/edge-UL.png) | `UL` | `([UR])m` | `[UL] M2 ([UL])i` | `LU'L'U  M2  U'LUL'` |
| ![Edge FL](images/cube/tiny/edge-FL.png) | `FL` | `([FR])m` | `[FL] M2 ([FL])i` | `U'L'U   M2  U'LU` |
| ![Edge DL](images/cube/tiny/edge-DL.png) | `DL` | `([DR])m` | `[DL] M2 ([DL])i` | `U'L2U   M2  U'L2U` |
| ![Edge BL](images/cube/tiny/edge-BL.png) | `BL` | `([BR])m` | `[BL] M2 ([BL])i` | `U'LU    M2  U'L'U` |

#### M-edges permutation
Notes:
- M-edges cannot be oriented during permutation process; use [edges orientation](#edges-orientation) patterns
- keep in mind the _target_ position
- patterns `UF` and `DB` are respectively one the inverse of the other
- patterns `UF` and `DB` don't have the usual format `Setup / M2 / Unsetup`

| piece | name | RH Setup | RH full | SM full |
| --- | --- | --- | --- | --- |
| ![Edge DF](images/cube/tiny/edge-DF.png) | `DF` (_buffer_) | – | – | – |
| ![Edge UB](images/cube/tiny/edge-UB.png) | `UB` | – | `[UB] M2 ([UB])i` | `M2` |

| piece | name | RH | SM |
| --- | --- | --- | --- |
| ![Edge UF](images/cube/tiny/edge-UF.png) | `UF` | `(U2M')2` | `U2M' U2M'` |
| ![Edge DB](images/cube/tiny/edge-DB.png) | `DB` | `([UF])i` | `MU2 MU2` |

### Corners permutation
(6 patterns)

#### R face corners permutation
Notes:
- keep in mind the _target_ position
- patterns `URF` and `DRB` are respectively one the inverse of the other
- patterns `URF` and `DRB` don't have the usual format `Setup / R2 / Unsetup`

| piece | name | RH Setup | RH full | SM full |
| --- | --- | --- | --- | --- |
| ![Corner DFR](images/cube/tiny/corner-DFR.png) | `DFR` (_buffer_) | – | – | – |
| ![Corner UBR](images/cube/tiny/corner-UBR.png) | `UBR` | – | `[UBR] R2 ([UBR])i` | `R2` |

| piece | name | RH | SM |
| --- | --- | --- | --- |
| ![Corner URF](images/cube/tiny/corner-URF.png) | `URF` | `U'R (F'RM'U) R2 (F'RM'U)i RU R2` | `U'R F'rU R2 U'r'F RU R2` |
| ![Corner DRB](images/cube/tiny/corner-DRB.png) | `DRB` | `([URF])i` | `R2 U'R' F'rU R2 U'r'F R'U` |

#### L face corners permutation
Notes for `DBL` and `UFL` patterns:
- first half of these Setup patterns move the piece in `ULB` position
- second half of these Setup patterns **is** the `ULB` pattern

| piece | name | RH Setup | RH full | SM full |
| --- | --- | --- | --- | --- |
| ![Corner DLF](images/cube/tiny/corner-DLF.png) | `DLF` | `[DL]` | `[DLF] R2 ([DLF])i` | `U'L2U          R2  U'L2U` |
| ![Corner ULB](images/cube/tiny/corner-ULB.png) | `ULB` | `(LU)' (LU)` | `[ULB] R2 ([ULB])i` | `L'U'LU         R2  U'L'UL` |
| ![Corner UFL](images/cube/tiny/corner-UFL.png) | `UFL` | `L [FL] [ULB]` | `[UFL] R2 ([UFL])i` | `L U'L'U L'U'LU  R2  U'L'UL U'LU L'` |
| ![Corner DBL](images/cube/tiny/corner-DBL.png) | `DBL` | `[DLF] [ULB]` | `[DBL] R2 ([DBL])i` | `U'L2U  L'U'LU  R2  U'L'UL U'L2U` |

## Orient and Permute Pieces

### Edges orientation and permutation
(8 patterns: 1 new pattern for every edge of L and R)

#### R face edges orientation and permutation
| piece | name | RH Setup | RH full | SM full |
| --- | --- | --- | --- | --- |
| ![Edge UR](images/cube/tiny/edge-UR.png) | `RU` | `x' ([BR])'` | `[RU] M2 ([RU])i` | `x U'RU    M2  U'R'U  x'` |
| ![Edge FR](images/cube/tiny/edge-FR.png) | `RF` | `x' ([DR])'` | `[RF] M2 ([RF])i` | `x U'R2U   M2  U'R2U  x'` |
| ![Edge DR](images/cube/tiny/edge-DR.png) | `RD` | `x' ([FR])'` | `[RD] M2 ([RD])i` | `x U'R'U   M2  U'RU   x'` |
| ![Edge BR](images/cube/tiny/edge-BR.png) | `RB` | `x' ([UR])'` | `[RB] M2 ([RB])i` | `x RU'R'U  M2  U'RUR' x'` |

#### L face edges orientation and permutation
| piece | name | RH Setup | RH full | SM full |
| --- | --- | --- | --- | --- |
| ![Edge UL](images/cube/tiny/edge-UL.png) | `LU` | `x' (([BR])')m` | `[LU] M2 ([LU])i` | `x UL'U'   M2  ULU'   x'` |
| ![Edge FL](images/cube/tiny/edge-FL.png) | `LF` | `x' (([DR])')m` | `[LF] M2 ([LF])i` | `x UL2U'   M2  UL2U'  x'` |
| ![Edge DL](images/cube/tiny/edge-DL.png) | `LD` | `x' (([FR])')m` | `[LD] M2 ([LD])i` | `x ULU'    M2  UL'U'  x'` |
| ![Edge BL](images/cube/tiny/edge-BL.png) | `LB` | `x' (([UR])')m` | `[LB] M2 ([LB])i` | `x L'ULU'  M2  UL'U'L x'` |

### Corners orientation and permutation
(14 patterns: 2 new patterns for every corner but the buffer)

#### R face corners orientation and permutation
Note: patterns for pieces `URF` and `DRB` don't have the usual format `Setup / R2 / Unsetup`

| piece | name | RH Setup | RH full | SM full |
| --- | --- | --- | --- | --- |
| ![Corner DFR](images/cube/tiny/corner-DFR.png) | `RDF` (_buffer_) | – | – | – |
| ![Corner DFR](images/cube/tiny/corner-DFR.png) | `FRD` (_buffer_) | – | – | – |
| ![Corner UBR](images/cube/tiny/corner-UBR.png) | `BRU` | `[LBU] L [LBU]` | `[BRU] R2 ([BRU])i` | `U'L' UL U'L' U  R2  U' LU L'U' LU` |
| ![Corner UBR](images/cube/tiny/corner-UBR.png) | `RUB` | `([BRU])i` | `[RUB] R2 ([RUB])i` | `U' LU L'U' LU   R2  U'L' UL U'L' U` |

| piece | name | RH | SM |
| --- | --- | --- | --- |
| ![Corner URF](images/cube/tiny/corner-URF.png) | `RFU` | `(F'R) (UR2U') R' (FR) (UR2U') R` | `F'RU R2 U'R'F RU R2 U'R` |
| ![Corner URF](images/cube/tiny/corner-URF.png) | `FUR` | `R2 U' RM'x L2M2 (ULU') R' (UL'U') L'R'U` | `R2 U'R M' x L2M2 ULU' R' UL'U'L' R' U` |
| ![Corner DRB](images/cube/tiny/corner-DRB.png) | `RBD` | `R'U R2 (URF)' (RU R2 (RU)i) F` | `R'U R2 U'R'F' RU R2 U'R'F` |
| ![Corner DRB](images/cube/tiny/corner-DRB.png) | `BDR` | `RUR' D (L2x2) U'RU (L2x2) U'D'R` | `RUR' D L2 x2 U'RU L2 x2 U' D' R` |

#### L face corners orientation and permutation
| piece | name | RH Setup | RH full | SM full |
| --- | --- | --- | --- | --- |
| ![Corner DLF](images/cube/tiny/corner-DLF.png) | `LFD` | `L2 [LBU]` | `[LFD] R2 ([LFD])i` | `L2 U'L'U        R2  U'LU L2` |
| ![Corner DLF](images/cube/tiny/corner-DLF.png) | `FDL` | `[LBU] L' ([LBU])i` | `[FDL] R2 ([FDL])i` | `U'L' U L'U' LU  R2  U'L' UL U' LU` |
| ![Corner ULB](images/cube/tiny/corner-ULB.png) | `LBU` | `U'L'U` | `[LBU] R2 ([LBU])i` | `U' L' U       R2  U' L U` |
| ![Corner ULB](images/cube/tiny/corner-ULB.png) | `BUL` | `y (RU) R2 (RU)i y'` | `[BUL] R2 ([BUL])i` | `y RU R2 U'R'  F2  RU R2 U'R' y'` |
| ![Corner UFL](images/cube/tiny/corner-UFL.png) | `FLU` | `R' (ULU')` | `[FLU] R2 ([FLU])i` | `R' ULU'  R2  UL'U' R` |
| ![Corner UFL](images/cube/tiny/corner-UFL.png) | `LUF` | `L' [LBU]` | `[LUF] R2 ([LUF])i` | `L'U'L'U  R2  U'LUL` |
| ![Corner DBL](images/cube/tiny/corner-DBL.png) | `BLD` | `([LBU])i` | `[BLD] R2 ([BLD])i` | `U'LU    R2  U'L'U` |
| ![Corner DBL](images/cube/tiny/corner-DBL.png) | `LDB` | `L [LBU]` | `[LDB] R2 ([LDB])i` | `LU'L'U  R2  U'LUL'` |

## Parity
(1 pattern)

- the parity involves 2 edges and 2 corners that need to be swapped
- in order to solve the parity, place your pieces in J-Perm position (a PLL pattern from the [CFOP method](http://en.wikipedia.org/wiki/CFOP_Method)) and then execute the pattern
- use Setup/Unsetup logic to set the pieces ready to be swapped
    - Setup:   `U'F2`
    - J-perm:  `L'U2 LU L'U2 RU' LUR'`
    - UnSetup: `F2U`

## Exercises

#### 1. Edges couples permutation
Using the M2R2 method, either for edges and for corners (except for M-edges), the full permutation pattern include a 180° rotation (for `M` or `R` layers).

This means that starting from a solved cube, if you perform a single permutation pattern you won't have the cube unscrambled unless you'll perform a second permutation pattern of the same type (edge or corner).
> eg. performing this pattern:  
> `[RF]` : `x U'R2U M2 U'R2U x'`  
> you'll see the `M` layer rotated half way around.  
![RF](images/cube/small/ex_rf.png)  
> So, to have the rest of the cube unscrambled, you'll need a second permutation:  
> `[FL]` : `U'L'U M2 U'LU`  
> Now all the cube is 'solved', except for pieces `FR`, `FL` and _buffer_ (`DF`).  
![RF-FL](images/cube/small/ex_rf-fl.png)  
> As you can see, the _buffer_ (`DF`) is in position `RF`, the piece `FR` is in position `LF` and the piece `FL` is in position `DF`.

#### 2. The parity pattern
The parity case involves these 4 pieces:  
![Parity](images/cube/small/parity.png)

In order to better understand this case and its solving sequence, blindly execute this sequence on a solved cube:
> `U-,F2,L-,U2,L+,U+,L-,U2,R+,U-,L+,U+,R-,F2,U+`  

Now your cube is in parity case, about 50% of solving processes.  
There are 2 edges and 2 corners (buffers and their opposites) that seems that cannot be placed correctly.  
![Parity](images/cube/small/parity-colors.png)

Executing back that same sequence will restore the cube at its previous state, which should be the solved state.  
It's composed by a Setup move (will call it `[S]`), the `J-perm` and then the relative Unsetup.  
Something like:
> `[S] [J-perm] [S']`

Here you can choose any pattern that swaps these 4 pieces, but i'm used to use the [J-perm (aka L-perm, Alg.7)](https://www.speedsolving.com/wiki/index.php/PLL#J_Permutation_:_a), from the PLL patterns of the Fridrich method, since it's quicker than others and uses only `L`/`U`/`R` rotations:
> `L-,U2,L+,U+,L-,U2,R+,U-,L+,U+,R-`

![J-Perm](images/cube/small/j-perm.png)

To let this pattern solve the parity though, first you need to place these pieces in a J-perm position (the Setup move):
> `U-,F2`

To make things clearer, consider the full parity pattern as follows:
> `(U-,F2)` , `(L-,U2,L+,U+,L-,U2,R+,U-,L+,U+,R-)` , `(F2,U+)`

| pieces | name | RH | SM |
| --- | --- | --- | --- | --- |
| ![J-Perm-a](images/cube/tiny/j-perm_a.png) | _J-Perm_ | `(L'U2) LU (L'U2) (RU') L (RU')i` | `L'U2 LU L'U2 RU' LUR'` |
| ![Parity](images/cube/tiny/parity.png) | _Parity_ | `(U'F2) [PTJ] (U'F2)i` | `U'F2 L'U2 LU L'U2 RU' LUR' F2U` |

Cube states in sequence:

| parity | setup | permutation | unsetup |
| --- | --- | --- | --- |
| ![Parity](images/cube/tiny/parity-colors.png) | ![J-Perm-a before](images/cube/tiny/j-perm_a-colors.png) | ![J-Perm-a after](images/cube/tiny/j-perm_a-colors-2.png) | ![Cube colors](images/cube/tiny/cube-colors.png) |

Also note that another suitable pattern could be the [N-perm](https://www.speedsolving.com/wiki/index.php/PLL#N_Permutation_:_b) using this other Setup move:
> `F2,y+`

So that another parity solving pattern could be:
> `(F2,y+)` , `(L-,U+,R-,U2,L+,U-,R+,L-,U+,R-,U2,L+,U-,R+,U+)` , `(y-,F2)`

| pieces | name | RH | SM |
| --- | --- | --- | --- | --- |
| ![N-Perm-b](images/cube/tiny/n-perm_b.png) | _N-Perm_ | `((L'UR') U2 (L'UR')')2 U` | `L'UR' U2 LU'R L'UR' U2 LU'R U` |
| ![Parity](images/cube/tiny/parity.png) | _Parity_ | `(F2y) [PTN] (F2y)i` | `F2y L'UR' U2 LU'R L'UR' U2 LU'R U y'F2` |

Cube states in sequence:

| parity | setup | permutation | unsetup |
| --- | --- | --- | --- |
| ![Parity](images/cube/tiny/parity-colors.png) | ![N-Perm-b before](images/cube/tiny/n-perm_b-colors.png) | ![N-Perm-b after](images/cube/tiny/n-perm_b-colors-2.png) | ![Cube colors](images/cube/tiny/cube-colors.png) |

#### 3. The parity pattern on L face
The parity case on `L` face involves these 4 pieces:  
![Parity](images/cube/small/parity-l.png)

The M2R2 method foresee the chance that the solver can use `DLF` as _corner buffer_ instead of `DFR`.  
Solving the cube this way though, all corners patterns for the `R` face should be swapped with the corresponding piece pattern for the `L` face (and viceversa).  
Furthermore, all corners patterns that perform permutations should also be _**mirrored**_.  
eg.
> `URF` must be swapped with `UFL` and mirrored:  
> so that in this case:  
> `URF` : `R' URU' RUR'U' L2 URU'R' UR'U' R `  
> and  
> `UFL` : `UL' FL'MU' L2 ULM'F' L'U' L2`

Once that said, when the parity occurs during this case of solving process, the parity will be seen on `M` and `L` face.  
![Parity L-face](images/cube/small/parity-l-colors.png)

As you can imagine, the parity solving pattern should slightly change, given that now the involved pieces are arranged as follows:  
![J-Perm-b](images/cube/small/j-perm_b.png)
> Setup : `(U'F2)m` : `U+,F2`  
> J-perm : `(L'U2 LU L'U2 RU' LUR')m` : `R+,U2,R-,U-,R+,U2,L-,U+,R-,U-,L+`  
> so the full parity on L face is:  
> `(U+,F2)` , `(R+,U2,R-,U-,R+,U2,L-,U+,R-,U-,L+)` , `(F2,U-)`

| pieces | name | RH | SM |
| --- | --- | --- | --- | --- |
| ![J-Perm-b](images/cube/tiny/j-perm_b.png) | _J-Perm_ | `((L'U2) LU (L'U2) (RU') L (RU')i)m` | `RU2 R'U' RU2 L'U R'U'L` |
| ![Parity](images/cube/tiny/parity-l.png) | _Parity_ | `((U'F2) [PTJ] (U'F2)i)m` | `UF2 RU2 R'U' RU2 L'U R'U'L F2U'` |

Cube states in sequence:

| parity | setup | permutation | unsetup |
| --- | --- | --- | --- |
| ![Parity](images/cube/tiny/parity-l-colors.png) | ![J-Perm-b before](images/cube/tiny/j-perm_b-colors.png) | ![J-Perm-b after](images/cube/tiny/j-perm_b-colors-2.png) | ![Cube colors](images/cube/tiny/cube-colors.png) |

Like the Parity on `R` face, here is the solving pattern using the _N-Perm_ instead of _J-Perm_:  
![J-Perm-a](images/cube/small/n-perm_b.png)
> Setup : `(F2y)m` : `F2,y-`  
> N-perm : `((L'UR' U2 LU'R)2 U)m` : `R+,U-,L+,U2,R-,U+,L-,R+,U-,L+,U2,R-,U+,L-,U-`  
> so the full parity on L face with N-perm is:  
> `(F2,y-)` , `(R+,U-,L+,U2,R-,U+,L-,R+,U-,L+,U2,R-,U+,L-,U-)` , `(y+,F2)`

| pieces | name | RH | SM |
| --- | --- | --- | --- | --- |
| ![N-Perm-a](images/cube/tiny/n-perm_a.png) | _N-Perm_ | `(((L'UR') U2 (L'UR')')2 U)m` | `RU'L U2 R'UL' RU'L U2 R'UL' U'` |
| ![Parity](images/cube/tiny/parity-l.png) | _Parity_ | `((F2y) [PTN] (F2y)i)m` | `F2y' RU'L U2 R'UL' RU'L U2 R'UL' U' yF2` |

Cube states in sequence:

| parity | setup | permutation | unsetup |
| --- | --- | --- | --- |
| ![Parity](images/cube/tiny/parity-l-colors.png) | ![N-Perm-a before](images/cube/tiny/n-perm_a-colors.png) | ![N-Perm-a after](images/cube/tiny/n-perm_a-colors-2.png) | ![Cube colors](images/cube/tiny/cube-colors.png) |

## Credits
All M2R2 patterns are taken from [Stefan Pochmann's M2R2 method](http://www.stefan-pochmann.info/spocc/blindsolving/M2R2/).  
All other patterns are taken from [PLL patterns](https://www.speedsolving.com/wiki/index.php/PLL).
