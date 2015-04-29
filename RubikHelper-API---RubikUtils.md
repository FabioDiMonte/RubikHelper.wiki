## Properties

### colors
```javascript
RubikHelper.static.RubikUtils.colors = {}
```

### patterns
```javascript
RubikHelper.static.RubikUtils.patterns = {}
```

### pieces
```javascript
RubikHelper.static.RubikUtils.pieces = {}
```

## Methods

### is.face
```javascript
RubikHelper.static.RubikUtils.is.face(move)
```

### is.slice
```javascript
RubikHelper.static.RubikUtils.is.slice(move)
```

### is.axis
```javascript
RubikHelper.static.RubikUtils.is.axis(move)
```

### is.move
```javascript
RubikHelper.static.RubikUtils.is.move(move)
```

### is.modifier
```javascript
RubikHelper.static.RubikUtils.is.modifier(move)
```

### is.rotation
```javascript
RubikHelper.static.RubikUtils.is.rotation(move)
```

### is.median
```javascript
RubikHelper.static.RubikUtils.is.median(move)
```

### is.pattern
```javascript
RubikHelper.static.RubikUtils.is.pattern(move)
```

### is.piece
```javascript
RubikHelper.static.RubikUtils.is.piece(move)
```

### is.edge
```javascript
RubikHelper.static.RubikUtils.is.edge(move)
```

### is.corner
```javascript
RubikHelper.static.RubikUtils.is.corner(move)
```

### is.buffer
```javascript
RubikHelper.static.RubikUtils.is.buffer(move)
```

### canbe.negative
```javascript
RubikHelper.static.RubikUtils.canbe.negative(move)
```

### canbe.mirror
```javascript
RubikHelper.static.RubikUtils.canbe.mirror(move)
```

### canbe.accepted
```javascript
RubikHelper.static.RubikUtils.canbe.accepted(move, but, only)
```

### service.targetOf
```javascript
RubikHelper.static.RubikUtils.service.targetOf(piece)
```

### service.moveCounter
```javascript
RubikHelper.static.RubikUtils.service.moveCounter(pattern, move)
```

### service.cloneCube
```javascript
RubikHelper.static.RubikUtils.service.cloneCube(cube)
```

### service.getPieceFromStickers
```javascript
RubikHelper.static.RubikUtils.service.getPieceFromStickers(stickers, cube)
```

### service.getStickersFromPiece
```javascript
RubikHelper.static.RubikUtils.service.getStickersFromPiece(piece, cube, includeMedian)
```

### service.getRotation
```javascript
RubikHelper.static.RubikUtils.service.getRotation(piece, toTarget)
```

### service.rotate
```javascript
RubikHelper.static.RubikUtils.service.rotate(piece, dir)
```

### service.getRotation
```javascript
RubikHelper.static.RubikUtils.service.getRotation(piece, toTarget)
```

### service.replaceMove
```javascript
RubikHelper.static.RubikUtils.service.replaceMove(moves, move, rep)
```

### service.notAcceptedWithPiece
```javascript
RubikHelper.static.RubikUtils.service.notAcceptedWithPiece(piece)
```

### math.multiply
```javascript
RubikHelper.static.RubikUtils.math.multiply(moves, times)
```

### math.negative
```javascript
RubikHelper.static.RubikUtils.math.negative(move)
```

### math.inverse
```javascript
RubikHelper.static.RubikUtils.math.inverse(move)
```

### math.mirror
```javascript
RubikHelper.static.RubikUtils.math.mirror(move, slice)
```

### math.negativePattern
```javascript
RubikHelper.static.RubikUtils.math.negativePattern(moves, only, but)
```

### math.inversePattern
```javascript
RubikHelper.static.RubikUtils.math.inversePattern(moves, only, but)
```

### math.mirrorPattern
```javascript
RubikHelper.static.RubikUtils.math.mirrorPattern(moves, slice)
```

### math.signSum
```javascript
RubikHelper.static.RubikUtils.math.signSum(sign_a, sign_b)
```

### math.signInverse
```javascript
RubikHelper.static.RubikUtils.math.signInverse(sign)
```

### expand.piece
```javascript
RubikHelper.static.RubikUtils.expand.piece(piece, full)
```

### expand.pattern
```javascript
RubikHelper.static.RubikUtils.expand.pattern(pattern)
```

### parse.moves
```javascript
RubikHelper.static.RubikUtils.parse.moves(sequence, uncollapse, caseSensitive, keepCase)
```

### parse.pieces
```javascript
RubikHelper.static.RubikUtils.parse.pieces(pieces, uncollapse)
```

### clear.all
```javascript
RubikHelper.static.RubikUtils.clear.all(sequence)
```

### clear.pieces
```javascript
RubikHelper.static.RubikUtils.clear.pieces(sequence)
```

### clear.sequence
```javascript
RubikHelper.static.RubikUtils.clear.sequence(sequence)
```

### clear.patterns
```javascript
RubikHelper.static.RubikUtils.clear.patterns(sequence_array)
```

### clear.adjustCase
```javascript
RubikHelper.static.RubikUtils.clear.adjustCase(move)
```

### clear.collapseSequence
```javascript
RubikHelper.static.RubikUtils.clear.collapseSequence(moves)
```

### clear.uncollapseSequence
```javascript
RubikHelper.static.RubikUtils.clear.uncollapseSequence(moves)
```

