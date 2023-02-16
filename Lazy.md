### Introduction
The `Lazy` non-terminal is used to solve circular dependencies in rules. For example: An expression contains multiple values, but a value can be an expression.

### Constructors
- `Lazy(Supplier<Rule> ruleSupplier)`: Takes a method that supplies a rule.

### Examples
```Java
static Rule brackets() {
    return new Multiple(true,
        new Literal("["),
        new Lazy(ThisClass::brackets),
        new Literal("]")
    );
}
```
**Matches**
```json
""
"[ ][ ]"
"[[] []]"
"[ [[][]] [] ]"
```

**Fails**
```json
"[["
"[]]"
```