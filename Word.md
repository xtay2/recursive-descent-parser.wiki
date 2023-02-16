### Introduction
The `Word` represents a terminal that can only contain of multiple chars inside a previously specified range.
To initialise it, call the constructor with the first and last char in the range (inklusive) and an optional maximum length. It gets used for identifiers and import-paths.

### Constructors
-  `Word(char from, char to)`: A word without a maximum length.
-  `Word(char from, char to, int maxLen)`: A word with a maximum length.

### Examples
```Java
new Word('a', 'z');    // Without max length
new Word('a', 'z', 5); // Max length of 5 chars
```
**Matches**
```json
"apple "
"hello"
" var"
```
**Fails**
```json
"0123"
"thisistoolong"
"no spaces allowed"
```