# TASK-3-ADEESA-FATIMA
Cryptographically secure Random Password Generator built with Python — uses secrets module, NIST SP 800-63-4 (2024) compliance, Shannon entropy analysis, and memory-efficient ''.join() pattern.
# Random Password Generator

## Project Description

The **Random Password Generator** is a cryptographically secure command-line tool built with Python as part of the DecodeLabs Industrial Training Program. It generates strong, unpredictable passwords using Python's `secrets` module — the enterprise-grade standard that draws from the operating system's hardware-level entropy sources, making it fundamentally more secure than the standard `random` module.

This project marks the transition from basic scripting to enterprise backend engineering. It covers library integration, string manipulation, memory-efficient algorithms, and real-world security standards — the same concepts used in professional authentication systems.

---

## Technologies Used

| Module | Purpose |
|---|---|
| `secrets` | Cryptographically secure random character selection (OS hardware entropy) |
| `string` | Standard character pools — `ascii_letters`, `digits`, `punctuation` |
| `math` | Shannon entropy calculation — `E = L x log2(R)` |

No third-party libraries required. Everything is built into Python 3.

---

## Features

- Cryptographically secure passwords using `secrets.choice()` — not `random.choice()`
- Custom password length (8 to 128 characters)
- Option to include or exclude special symbols
- Guaranteed at least one letter, one digit, and one symbol in every password
- Shannon entropy calculation displayed with every password
- Password strength rating (Very Weak to Ultra Strong)
- Estimated crack time at 10 billion guesses per second (GPU attack simulation)
- NIST SP 800-63-4 (2024) compliance check
- Fisher-Yates shuffle using `secrets.randbelow()` for true randomness
- Memory-efficient `''.join(list)` pattern — O(N) not O(N^2)
- Full input validation with `try/except ValueError`
- Generate multiple passwords in one session

---

## Project Structure

```
password_generator/
└── password_generator.py    # Complete script (single file)
```

---

## How to Run

### Requirements
- Python 3.6 or higher
- No external libraries needed

### Steps

```bash
# Run directly
python password_generator.py
```
### Sample Session

```
=======================================================
    DECODELABS -- RANDOM PASSWORD GENERATOR
      Python Programming | Project 3 | 2026
=======================================================
  Security Level: Cryptographic (secrets module)
  Standard      : NIST SP 800-63-4 (2024)
=======================================================

  Enter password length (8-128): 16
  Include special symbols (!@#$...) ? (y/n): y

=======================================================
  GENERATED PASSWORD
-------------------------------------------------------
  \fGnrX6%gd8_!6Or
-------------------------------------------------------
  Length          : 16 characters
  Character pool  : 94 characters
  Entropy         : 104.9 bits  (E = L x log2(R))
  Strength        : ULTRA STRONG -- enterprise/military grade
  Estimated crack : 1.18e+11 thousand years  (at 10B guesses/sec)
  RNG used        : secrets module  (OS hardware entropy)
  NIST 2024       : Compliant
=======================================================
```
## Code Description

### Phase 1 — Input and Validation
The `get_valid_length()` function accepts a password length between 8 and 128. Any non-numeric input is caught by `try/except ValueError`. If the length is below 15, a NIST 2024 compliance warning is displayed. The `get_symbol_preference()` function determines whether to include special characters.

### Phase 2 — Password Generation Engine
The `generate_password()` function is the core engine. It first guarantees one character from each required category (letter, digit, symbol) using `secrets.choice()`, then fills the remaining length from the full character pool. Characters are stored in a list (not concatenated as a string) to avoid the O(N^2) memory problem caused by Python's string immutability. A Fisher-Yates shuffle using `secrets.randbelow()` randomizes the final order before `''.join()` assembles the password in a single O(N) memory allocation.

### Phase 3 — Output and Security Analysis
The `display_result()` function calculates Shannon entropy using the formula `E = L x log2(R)` where L is the password length and R is the character pool size. It then maps this entropy to a strength label, estimates the crack time against a 10-billion-guesses-per-second GPU attack, and checks NIST 2024 compliance.

---
## Key Concepts Demonstrated

| Concept | Implementation |
|---|---|
| Library Integration | `import secrets`, `import string`, `import math` |
| Cryptographic Security | `secrets.choice()` replaces `random.choice()` |
| String Manipulation | `string.ascii_letters`, `string.digits`, `string.punctuation` |
| Memory Efficiency | `''.join(list)` pattern -- O(N) linear complexity |
| Information Theory | Shannon entropy: `E = L x log2(R)` |
| Defensive Coding | `try/except ValueError` + range validation |
| IPO Model | Input (validate) -> Process (generate) -> Output (display + analyze) |
| NIST 2024 Compliance | Minimum 15 chars, maximum 128 chars |

---
## Why `secrets` and Not `random`?

The standard `random` module uses the **Mersenne Twister** algorithm — a deterministic pseudo-random number generator seeded by the predictable system clock. An attacker who knows the seed can predict every character. The `secrets` module, introduced in Python 3.6, taps directly into the operating system's highest-quality entropy sources (hardware-level noise), making the output completely unpredictable and suitable for security-critical applications.

---

## Security Reference

| Password Length | Complexity | Estimated Crack Time |
|---|---|---|
| 8 characters | 62^8 | 2 days |
| 10 characters | 62^10 | 5 years |
| 16 characters | 62^16 | Millions of years |

*Based on NIST SP 800-63-4 (2024) guidelines and modern GPU brute-force benchmarks.*
*Built with Python 3 · secrets · string · math 
