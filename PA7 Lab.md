# CSE 8A PA7 Lab

March 3, 2026

---

## Introduction

Welcome to your PA7 Lab!

Today you will learn about **bitwise operations** in Python: AND (`&`), OR (`|`), left shift (`<<`), and right shift (`>>`). These operations let you manipulate individual bits of an integer directly, which will help you understand PA7. This is also a powerful tool in many real-world applications. By the end of this lab, you should feel comfortable using these operators on plain integers, no manual binary conversion needed.

---

## Learning Goals

By the end of this lab, you will be able to:

- Use Python's bitwise operators (`&`, `|`, `<<`, `>>`) directly on integers
- Extract specific bits from an integer using `&` and `>>`
- Combine bit values using `<<` and `|`
- Understand that you do **not** need to manually convert numbers to binary to use these operators

---

## Part 1: Bitwise Operations

### What Are Bitwise Operations?

Every integer in Python is stored internally as a sequence of binary digits (bits). Bitwise operations let you manipulate those bits directly. The four operations we will cover today are:

| Operator | Name        | Description                                   |
|----------|-------------|-----------------------------------------------|
| `&`      | Bitwise AND | Result bit is `1` only if **both** bits are `1` |
| `\|`     | Bitwise OR  | Result bit is `1` if **either** bit is `1`    |
| `<<`     | Left Shift  | Shifts all bits left by `n` positions         |
| `>>`     | Right Shift | Shifts all bits right by `n` positions        |

---

### Bitwise AND (`&`)

The `&` operator compares each bit of two numbers. A result bit is `1` only when **both** corresponding bits are `1`.

```
  1 1 0 0 1 0 0 0   (200)
& 0 0 0 0 1 1 1 1   (15)
= 0 0 0 0 1 0 0 0   (8)
```

```python
print(200 & 15)    # 8
print(255 & 15)    # 15   (11111111 & 00001111 = 00001111)
print(170 & 15)    # 10   (10101010 & 00001111 = 00001010)
```

**Key use case — masking:** AND is perfect for **extracting** specific bits. By ANDing with a number that has `1`s only in the positions you care about (called a **mask**), you zero out everything else.

```python
mask = 0b00001111   # keep only the rightmost 4 bits
print(200 & mask)   # 8    — lower 4 bits of 11001000 are 1000
print(255 & mask)   # 15   — lower 4 bits of 11111111 are 1111
```

You can also write the mask as a plain integer — `0b00001111` is the same as `15`:

```python
print(200 & 15)     # 8    — exact same result
```

---

### Bitwise OR (`|`)

The `|` operator compares each bit of two numbers. A result bit is `1` if **either** corresponding bit is `1`.

```
  1 1 0 0 0 0 0 0   (192)
| 0 0 0 0 1 0 0 0   (8)
= 1 1 0 0 1 0 0 0   (200)
```

```python
print(192 | 8)    # 200
print(0   | 15)   # 15
print(240 | 15)   # 255   (11110000 | 00001111 = 11111111)
```

**Key use case — combining:** OR is perfect for **merging** two bit patterns together. If you have the upper half of a number and the lower half stored separately, OR combines them into one value.

---

### Left Shift (`<<`)

`num << n` shifts all the bits of `num` to the **left** by `n` positions. Zeros fill in from the right.

```
  0 0 0 0 1 1 0 0   (12)  <<  4
= 1 1 0 0 0 0 0 0   (192)
```

```python
print(12 << 4)    # 192
print(1  << 4)    # 16
print(3  << 4)    # 48    (00000011 becomes 00110000)
```

**Shortcut:** Left-shifting by `n` is the same as multiplying by `2ⁿ`.

```python
print(5 << 2)    # 20    (same as 5 * 4)
print(5 << 3)    # 40    (same as 5 * 8)
```

---

### Right Shift (`>>`)

`num >> n` shifts all the bits of `num` to the **right** by `n` positions. Bits shifted off the right end are discarded, and zeros fill in from the left.

```
  1 1 0 0 1 0 0 0   (200)  >>  4
= 0 0 0 0 1 1 0 0   (12)
```

```python
print(200 >> 4)   # 12
print(255 >> 4)   # 15    (11111111 becomes 00001111)
print(128 >> 4)   # 8     (10000000 becomes 00001000)
```

**Shortcut:** Right-shifting by `n` is the same as integer division by `2ⁿ`.

```python
print(200 >> 4)   # 12    (same as 200 // 16)
print(40  >> 3)   # 5     (same as 40 // 8)
```

---

## Part 2: A Common Misunderstanding

> **"Do I need to convert to binary before using these operators?"**

**No!** Python's bitwise operators work directly on integers. You never need to call `bin()` or manually convert anything. Just write the expression and Python handles the bits internally.

```python
# UNNECESSARY
num = 200
binary_str = bin(num)       # '0b11001000'
# ... now you're stuck with a string, not an int

# CORRECT: use the operator directly on the integer
num = 200
result = num >> 4            # Python handles the bits for you
print(result)                # 12
```

The only time `bin()` is useful is for **debugging** — to visually check what bits a number has:

```python
print(bin(200))    # '0b11001000'  ← just for your eyes
print(200 >> 4)    # 12            ← this is what you actually use
```

---

## Part 3: Implement Nibble Functions

An 8-bit number (0–255) can be split into two **nibbles** — each nibble is 4 bits (a value from 0 to 15):

```
  1 1 0 0 1 0 0 0   (200)
  |-------|-------|
   upper     lower
   nibble    nibble
  (1100=12) (1000=8)
```

You will implement three functions in a file called `pa7_lab.py`.

---

### `def get_lower_nibble(num)`

Returns the lower (rightmost) 4 bits of `num` as an integer.

- You can assume `num` is an integer between 0 and 255 inclusive.
- **Hint:** Use `&` with an appropriate mask to keep only the lower 4 bits.

```python
def get_lower_nibble(num):
    # TODO: return the lower 4 bits of num
    pass
```

Expected outputs:
```python
print(get_lower_nibble(200))   # 8    (lower 4 bits of 11001000 are 1000)
print(get_lower_nibble(255))   # 15   (lower 4 bits of 11111111 are 1111)
print(get_lower_nibble(16))    # 0    (lower 4 bits of 00010000 are 0000)
print(get_lower_nibble(171))   # 11   (lower 4 bits of 10101011 are 1011)
```

---

### `def get_upper_nibble(num)`

Returns the upper (leftmost) 4 bits of `num` as an integer.

- You can assume `num` is an integer between 0 and 255 inclusive.
- **Hint:** Use `>>` to shift the upper bits into the lower position.

```python
def get_upper_nibble(num):
    # TODO: return the upper 4 bits of num
    pass
```

Expected outputs:
```python
print(get_upper_nibble(200))   # 12   (upper 4 bits of 11001000 are 1100)
print(get_upper_nibble(255))   # 15   (upper 4 bits of 11111111 are 1111)
print(get_upper_nibble(16))    # 1    (upper 4 bits of 00010000 are 0001)
print(get_upper_nibble(171))   # 10   (upper 4 bits of 10101011 are 1010)
```

---

### `def combine_nibbles(upper, lower)`

Combines two 4-bit values into a single 8-bit number by placing `upper` in the top 4 bits and `lower` in the bottom 4 bits.

- You can assume both `upper` and `lower` are integers between 0 and 15 inclusive.
- **Hint:** Use `<<` to move `upper` into position, then use `|` to merge with `lower`.

```python
def combine_nibbles(upper, lower):
    # TODO: combine upper and lower into one 8-bit number
    pass
```

Expected outputs:
```python
print(combine_nibbles(12, 8))    # 200   (1100 0000 | 0000 1000 = 11001000)
print(combine_nibbles(15, 15))   # 255   (1111 0000 | 0000 1111 = 11111111)
print(combine_nibbles(0,  0))    # 0
print(combine_nibbles(10, 11))   # 171   (1010 0000 | 0000 1011 = 10101011)
```

---

### Verify your work

If your three functions are correct, this round-trip should always hold:

```python
num = 200
upper = get_upper_nibble(num)
lower = get_lower_nibble(num)
print(combine_nibbles(upper, lower))   # Should print 200
```

Try it with a few other values like `0`, `127`, `171`, and `255`.

---

## Part 4: Lab Quiz (~15 minutes)

Make sure to review the lab activity today! The lab quiz will test material based on what you learned in this lab.
