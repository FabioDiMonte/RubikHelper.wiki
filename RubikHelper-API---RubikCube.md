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
```javascript
function RubikCube(ID, options)
```

## Params

| name | type | notes |
|---|---|---|
| [`ID`](#param-id) | `String` | main container's ID attribute |
| [`options`](#param-options) | `Object` | custom option object |

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| [`pieceSize`](#_optionspiecesize) | `Number` | `30` |  |
| [`showAxis`](#_optionsshowaxis) | `Boolean` | `false` |  |

## Properties

| name | type | notes |
| --- | --- | --- |
| [`$el`](#$el) | `jQuery` |  |
| [`_options`](#_options) | `Object` |  |
| [`_currentCube`](#_currentcube) | `Object` |  |

## Methods

| name | returns | notes |
| --- | --- | --- |
| [`axisRotation(move)`](#axisrotation) | `String` |  |
| [`didRender()`](#didrender) | `void` | does nothing here: needs to be overridden |
| [`execute(sequence, duration)`](#execute) | `void` |  |
| [`getCube()`](#getcube) | `Object` |  |
| [`getPiece(piece)`](#getpiece) | `String` | calls [`getStickersFromPiece`](./RubikHelper-API---RubikUtils#servicegetstickersfrompiece) on [RubikUtils.service](./RubikHelper-API---RubikUtils#rubikutilsservice). |
| [`orientedPiece(target, move)`](#orientedpiece) | `String` |  |
| [`render(pieces)`](#render) | `void` | does nothing here: needs to be overridden |
| [`rotatedPieces(move)`](#rotatedpieces) | `Object` |  |
| [`setCube(cube)`](#setcube) | `void` |  |
| [`setPiece(piece, stickers)`](#setpiece) | `void` |  |
| [`updateColors(colors)`](#updatecolors) | `void` |  |
| [`willRender()`](#willrender) | `void` | does nothing here: needs to be overridden |

# Details
[Params](#params-detailed) | 
[Options](#options-detailed) | 
[Properties](#properties-detailed) |
[Methods](#methods-detailed)

## Params detailed

### ID
type `String`

Main container's ID attribute

### options
type `Object`

Custom option object

## Options detailed

### _options.pieceSize
type `Number`  
default `30`

### _options.showAxis
type `Boolean`  
default `false`

## Properties detailed

### $el
type `jQuery`

### _options
type `Object`

### _currentCube
type `Object`

## Methods detailed

### axisRotation
```javascript
function axisRotation(move)
```
Returns the axis rotation corresponding to the given `move`.
- params
    - `{String}` `move`
- returns
    - `{String}`

### didRender
```javascript
function didRender()
```
Callback after `render()` calls.
- returns
    - `void`

### execute
```javascript
function execute(sequence, duration)
```

- params
    - `{Array}` `sequence`
    - `{Number}` `duration`
- returns
    - `void`

### getCube
```javascript
function getCube()
```

- returns
    - `{Object}`

### getPiece
```javascript
function getPiece(piece)
```
Calls [`RubikUtils.service.getStickersFromPiece`](./RubikHelper-API---RubikUtils#servicegetstickersfrompiece) to retrieve current stickers on given `piece` and returns them as string.
- params
    - `{String}` `piece`
- returns
    - `{String}`

### orientedPiece
```javascript
function orientedPiece(target, move)
```

- params
    - `{String}` `target`
    - `{String}` `move`
- returns
    - `{String}`

### render
```javascript
function render(pieces)
```

- params
    - `{Array}` `pieces`
- returns
    - `void`

### rotatedPieces
```javascript
function rotatedPieces(move)
```

- params
    - `{String}` `move`
- returns
    - `{Object}`

### setCube
```javascript
function setCube(cube)
```

- params
    - `{Object}` `cube`
- returns
    - `void`

### setPiece
```javascript
function setPiece(piece, stickers)
```

- params
    - `{String}` `piece`
    - `{String}` `stickers`
- returns
    - `void`

### updateColors
```javascript
function updateColors(colors)
```

- params
    - `{Object}` `colors`
- returns
    - `void`

### willRender
```javascript
function willRender()
```
Callback before `render()` calls.
- returns
    - `void`

