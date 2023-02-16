### Introduction
The `Alteration` is a non-terminal that matches zero or one of the passed tokens, depending on wether true was passed for "optional" in the constructor.

### Constructors
- `Alteration(boolean optional, String... literals)`: Maps the passed strings to [literals](https://github.com/xtay2/recursive-descent-parser/wiki/Literal). The optional tells if a blank string should get matched.
- `Alteration(boolean optional, Rule... rules)`: Takes at least 2 rules. The optional tells if a blank string should get matched.

### Examples
```Java
new Alteration(new Word('a', 'z'), new Word('A', 'Z'));
```
**Matches**
```json
"hello "
" HELLO"
```
**Fails**
```json
"Hello"
"123"
```