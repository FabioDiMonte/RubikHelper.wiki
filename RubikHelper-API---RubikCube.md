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
| [`options`](#options) | `Object` |  |
| [`currentCube`](#currentcube) | `Object` |  |

## Methods

| name | returns | notes |
| --- | --- | --- |
| [`willRender()`](#willrender) | `void` | does nothing here: needs to be overridden |
| [`didRender()`](#didrender) | `void` | does nothing here: needs to be overridden |
| [`render(pieces)`](#render) | `void` | does nothing here: needs to be overridden |
| [`getCube()`](#getcube) | `Object` | shorthand for [getObjectFromCube](#getobjectfromcube) |
| [`setCube(cube)`](#setcube) | `void` | shorthand for [setCubeFromObject](#setcubefromobject) |
| [`execute(sequence, duration)`](#execute) | `void` | shorthand for [setCubeFromSequence](#setcubefromsequence) |
| [`getObjectFromCube()`](#getobjectfromcube) | `Object` |  |
| [`setCubeFromObject(cube)`](#setcubefromobject) | `void` |  |
| [`setCubeFromSequence(sequence, duration)`](#setcubefromsequence) | `void` |  |
| [`getPiece(piece)`](#getpiece) | `String` | calls [`RubikUtils.service.getStickersFromPiece`](./RubikUtils#servicegetstickersfrompiece) |
| [`setPiece(piece, stickers)`](#setpiece) | `void` | shorthand for [setPieceFromStickers](#setpiecefromstickers) |
| [`setPieceFromStickers(piece, stickers)`](#setpiecefromstickers) | `void` |  |
| [`updateColors(colors)`](#updatecolors) | `void` |  |
| [`axisRotation(move)`](#axisrotation) | `String` |  |
| [`rotatedPieces(move)`](#rotatedpieces) | `Object` |  |
| [`orientedPiece(target, move)`](#orientedpiece) | `String` |  |

# Details
[Params](#params-detailed) | 
[Options](#options-detailed) | 
[Properties](#properties-detailed) |
[Methods](#methods-detailed)

## Params detailed

## Options detailed

## Properties detailed

## Methods detailed

