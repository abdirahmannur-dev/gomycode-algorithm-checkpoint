# Sentence Analysis Algorithm

A GoMyCode checkpoint written in **pseudocode**. The algorithm reads a sentence character by character and calculates its length, number of words, and number of vowels.

## Problem Statement

Write an algorithm that reads a sentence ending with a point (`.`), one character at a time, and determines:

1. The **length** of the sentence (number of characters, including the point).
2. The **number of words** (words are separated by a single space).
3. The **number of vowels**.

### Rules

- Each character is treated separately.
- The last character is the point.
- Use three variables as counters.

## Files

| File | Description |
|------|-------------|
| `checkpoint.algo` | The commented pseudocode solution |
| `README.md` | Project documentation |

## How It Works

### Variables

| Variable | Type | Purpose |
|----------|------|---------|
| `c` | character | The character currently being read |
| `length` | integer | Counts every character |
| `words` | integer | Counts words (spaces + 1) |
| `vowels` | integer | Counts vowels (a, e, i, o, u, in small or capital letters) |

### Logic

1. Set `length = 0`, `words = 1`, `vowels = 0`.
   `words` starts at 1 because the last word ends with the point, not a space.
2. Read the first character.
3. While the character is not a point:
   - Add 1 to `length`.
   - If the character is a space, add 1 to `words`.
   - If the character is a vowel, add 1 to `vowels`.
   - Read the next character.
4. After the loop, add 1 to `length` to count the point itself.
5. Display the three results.

## Pseudocode

```
ALGORITHM sentenceAnalysis
VARIABLES
    c : character
    length : integer
    words : integer
    vowels : integer
BEGIN
    length ← 0
    words ← 1
    vowels ← 0

    READ(c)

    WHILE (c ≠ '.') DO
        length ← length + 1

        IF (c = ' ') THEN
            words ← words + 1
        END IF

        IF (c = 'a' OR c = 'e' OR c = 'i' OR c = 'o' OR c = 'u' OR
            c = 'A' OR c = 'E' OR c = 'I' OR c = 'O' OR c = 'U') THEN
            vowels ← vowels + 1
        END IF

        READ(c)
    END WHILE

    length ← length + 1

    WRITE("Length: ", length)
    WRITE("Words: ", words)
    WRITE("Vowels: ", vowels)
END
```

## Example

**Input:** `My name is Abdirahman.`

| Result | Value | Explanation |
|--------|-------|-------------|
| Length | 22 | 21 characters + the point |
| Words | 4 | 3 spaces + 1 |
| Vowels | 7 | a, e, i, A, i, a, a |

## Key Concepts

- **Loop with a stop condition:** the `WHILE` loop runs until the point is read.
- **Reading before the loop:** the first `READ(c)` gives the loop something to test.
- **Reading at the end of the loop:** the last `READ(c)` moves to the next character. Without it, the loop never ends.
- **Counting the point:** the loop stops at the point before counting it, so one extra line adds it to `length`. Remove that line if the point should not be counted.

## Author

Abdirahman Nur