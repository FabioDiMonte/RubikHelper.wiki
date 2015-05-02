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
| [`pieceSize`](#optionspiecesize) | `Number` | `30` |  |
| [`showAxis`](#optionsshowaxis) | `Boolean` | `false` |  |

## Properties

| name | type | notes |
| --- | --- | --- |
| [`$el`](#$el) | `jQuery` |  |
| [`_options`](#options) | `Object` |  |
| [`_currentCube`](#currentcube) | `Object` |  |

## Methods

| name | returns | notes |
| --- | --- | --- |
| [`axisRotation(move)`](#axisrotation) | `String` |  |
| [`didRender()`](#didrender) | `void` | does nothing here: needs to be overridden |
| [`execute(sequence, duration)`](#execute) | `void` |  |
| [`getCube()`](#getcube) | `Object` |  |
| [`getPiece(piece)`](#getpiece) | `String` | calls [`RubikUtils.service.getStickersFromPiece`](./RubikHelper-API---RubikUtils#servicegetstickersfrompiece) |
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

## Options detailed

## Properties detailed

## Methods detailed

