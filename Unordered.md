### Introduction
This non-terminal tries to match all passed rules in no specific order.

### Constructors
- `Unordered(String... literals)`: Maps the passed strings to [literals](https://github.com/xtay2/recursive-descent-parser/wiki/Literal).
- `Unordered(Rule... rules)`: Takes atleast 2 rules. 
- `Unordered(BiFunction<Unordered, Set<Token>, TokenSet> tokenFactory, String... literals)`: Like the string-constructor but takes an additional factory-method to produce a token instance.
- `Unordered(BiFunction<Unordered, Set<Token>, TokenSet> tokenFactory, Rule... rules)`: Like the default-constructor but takes an additional factory-method to produce a token instance.

### Examples
```Java
new Unordered("public", "static", "final");
```
**Matches**
```json
"public static final"
"publicfinalstatic"
"final   publicstatic"
```
**Fails**
```json
"public static"
"public public static final"
```