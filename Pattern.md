### Introduction
The `Pattern` is a terminal that matches any pre-specified regex. It gets used primarily for identifiers.

### Constructors
- `Section(String regex)`: Creates a rule from a regex.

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