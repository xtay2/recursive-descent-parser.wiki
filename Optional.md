### Introduction
Optional is a terminal that combines the effect of another rule with the ability to match a blank string. 

### Constructors
- `Optional(Rule rule)`: The passed rule has to be a non optional rule.

### Examples
```Java
new Optional(new Literal("abc"));
```
**Matches**
```json
""
"   "
" abc "
```
**Fails**
```json
"ab"
```