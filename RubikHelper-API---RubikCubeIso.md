[Overview](#overview) | 
[Details](#details) | 
[Examples](#examples)

# Overview
```javascript
RubikHelper.cube.RubikCube
```
Prototype Base Class with useful methods to display a Rubik Cube and perform face/slice rotations.

[Constructor](#constructor) |
[Params](#params) |
[Options](#options) | 
[Properties](#properties) | 
[Methods](#methods)

## Constructor
Extends [`RubikCube`](./RubikHelper-API---RubikCube).
```javascript
function RubikCubeIso(ID, options)
```

## Params
`RubikCubeIso` does not have custom params. See [`RubikCube`](./RubikHelper-API---RubikCube#params) for details.

## Options
`RubikCubeIso` does not have custom options. See [`RubikCube`](./RubikHelper-API---RubikCube#options) for details.

## Properties

| name | type | notes |
| --- | --- | --- |
| [`_renderOptions`](#_renderoptions) | `Object` |  |
| [`iso`](#iso) | `Object` |  |

## Methods

| name | returns | notes |
| --- | --- | --- |
| [`backfaceState()`](#backfacestate) | `Boolean` |  |
| [`backfaceToggle(force)`](#backfacetoggle) | `void` |  |
| [`getImage()`](#getimage) | `String` |  |
| [`highlight(pieces)`](#highlight) | `void` |  |

# Details
[Params](#params-detailed) | 
[Options](#options-detailed) | 
[Properties](#properties-detailed) |
[Methods](#methods-detailed)

## Params detailed
`RubikCubeIso` does not have custom params. See [`RubikCube`](./RubikHelper-API---RubikCube#params-detailed) for details.

## Options detailed
`RubikCubeIso` does not have custom options. See [`RubikCube`](./RubikHelper-API---RubikCube#options-detailed) for details.

## Properties detailed

### _renderOptions
type `Object`

### iso
type `Object`

## Methods detailed

### backfaceState
```javascript
function backfaceState()
```

- returns
    - `{Boolean}`

### backfaceToggle
```javascript
function backfaceToggle(force)
```

- params
    - `{Boolean}` `force`
- returns
    - `void`

### getImage
```javascript
function getImage()
```

- returns
    - `{String}`

### highlightPieces
```javascript
function highlightPiece(pieces)
```

- params
    - `{Array}` `pieces`
- returns
    - `void`

