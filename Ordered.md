### Introduction
The Ordered class is a multi-nonterminal collection that represents a sequence of tokens that should match the specified rules in the same order. It extends the MultiNonTerminalCollection abstract class and implements its abstract methods.

### Constructors
- `Ordered(Rule... rules)`: constructs an Ordered object with the given rules.
- `Ordered(BiFunction<Ordered, Token[], TokenArray> tokenFactory, Rule... rules)`: constructs an Ordered object with the given rules and a token factory.

### Methods
- `tokenize(String input): TokenArray`: tokenizes the input string according to the ordered sequence of rules.
- `matches(String input): boolean`: returns true if the input string matches the ordered sequence of rules.
- `maxMatchLength(String input): int`: returns the length of the longest substring of the input string that matches the ordered sequence of rules.
- `firstMatch(String input): int`: returns the index of the first occurrence of a character within the ordered sequence of rules in the input string.

### Examples
```Java
new Ordered(new Literal("abc"), new Word('0', '9');
```
**Matches**
```json
"abc 123"
"abc0"
```
**Fails**
```json
"abc"
"012 abc"
```