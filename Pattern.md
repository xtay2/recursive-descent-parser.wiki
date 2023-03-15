### Introduction
The `Pattern` is a terminal that matches any pre-specified regex. It gets used primarily for identifiers.

### Constructors
1) `Section(String regex)`:
    - Converts the regex to a java.util.regex.Pattern
    - Calls constructor 2
2) `Section(java.util.regex.Pattern pattern)`:
    - Matches the whole pattern
    - tokenize() Produces a [TerminalToken](TerminalToken) when matched
3) `Section(Function<String, TerminalToken> tokenFactory, String regex)`:
    - Converts the regex to a java.util.regex.Pattern
    - Calls constructor 4
4) `Section(Function<String, TerminalToken> tokenFactory, java.util.regex.Pattern pattern)`:
    - Matches the whole pattern
    - tokenize() calls the tokenFactory when matched

### Examples

```java
new Pattern("[a-zA-Z_]+");
```
**Matches**
```json
"hello_world"
"HelloWorld"
"HELLO_WORLD"
"___"
```

**Fails**
```json
""
"Hello-World"
```