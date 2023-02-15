### Introduction
The Word class represents a terminal that can only contain of multiple chars inside a previously specified range.
To initialise it, call the constructor with the first and last char in the range (inklusive) and an optional maximum length.

### Constructors
-  Word(char from, char to): A word without a maximum length.
-  Word(char from, char to, int maxLen): A word with a maximum length.

### Methods
- `matches(String input): boolean`: returns true if the input string matches the range of characters, and if the length of the string is smaller or equal to the maximum length.
- `maxMatchLength(String input): int`: returns the length of the longest substring of the input string, counting leading whitespaces. If there is no match, returns 0.
- `firstMatch(String input): int`: returns the index of the first occurrence of a character within the range in the input string. If there is no match, returns the length of the input string.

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