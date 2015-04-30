[Overview](#overview) | 
[Details](#details) | 
[Examples](#examples)

# Overview
```javascript
RubikHelper.static.RubikTeacher
```
Static Class that provides methods and constants in order to explain the [solving process](./RubikHelper-API---RubikSolver#solvefull).

[Properties](#properties) | 
[Methods](#methods)

## Properties

| name | type | notes |
| --- | --- | --- |
| [`constants`](#constants) | `Array` |  |

## Methods

| name | returns | notes |
| --- | --- | --- |
| [`explain(name, value)`](#explain) | `Object` |  |
| [`explainAll(array, log)`](#explainall) | `Array` |  |

# Details
[Properties](#properties-detailed) |
[Methods](#methods-detailed)

## Properties detailed

### constants
```javascript
RubikHelper.static.RubikTeacher.constants = {}
```

## Methods detailed

### explain
```javascript
RubikHelper.static.RubikTeacher.explain(name, value)
```
- params
    - `{String}` `name` :
    - `{String}` `value` :
- returns
    - `{Object}`
        - `{String}` `m` : message
        - `{Number}` `g` : group ID
        - `{Number}` `p` : priority

### explainAll
```javascript
RubikHelper.static.RubikTeacher.explainAll(steps, log)
```
- params
    - `{Array}` `steps` :
    - `{Boolean}` `log` :
- returns
    - `{Array}`
