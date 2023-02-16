### Introduction
The `Multiple`-terminal tries to match one rule zero or more times.

### Constructors
- `Multiple(boolean optional, Rule rule)`: If false is passed for "optional", the rule has to match once, if it's true, it can match the empty string.
- `Multiple(boolean optional, Rule... rules)`: Like the default constructor, but groups the passed into an Ordered-rule.
- `Multiple(boolean optional, BiFunction<Multiple, List<Token>, TokenList> tokenFactory, Rule rule)`: Like the default constructor, but allows for a token-factory-method that creates a TokenList.

### Examples
```Java
new Multiple(false, new Word('a', 'z'));
```
**Matches**
```json
"this wonderful sentence"
"only lowercase"
```
**Fails**
```json
""
"No Uppercase"
"123"
```