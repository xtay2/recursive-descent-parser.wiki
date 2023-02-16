### Introduction
The `Literal` represents a terminal string in an EBNF which is a symbol that cannot be further decomposed into smaller sections. To initialise it, call the constructor with a literal `String`.

### Examples
```Java
new Literal("abc");
```
**Matches**
```json
"abc"
" abc "
"   abc"
```
**Fails**
```json
"ab c"
"ab"
"Hello"
```