# Longest Valid Parentheses

This repository contains my Python solution for the **Longest Valid Parentheses** problem.

## Problem Statement

Given a string containing only `'('` and `')'`, return the length of the longest valid (well-formed) parentheses substring.

### Example

**Input**
```text
(()
```

**Output**
```text
2
```

**Input**
```text
)()())
```

**Output**
```text
4
```

---

## Approach

I solved this problem using a **stack**.

- The stack stores the indices of parentheses instead of the characters.
- It starts with `-1` as a base index to handle valid substrings from the beginning.
- Whenever an opening parenthesis `'('` is found, its index is pushed onto the stack.
- When a closing parenthesis `')'` is encountered, the top element is removed.
- If the stack becomes empty, the current index is added as the new base.
- Otherwise, the length of the current valid substring is calculated and compared with the maximum length found so far.

---

## Complexity Analysis

- **Time Complexity:** **O(n)**
  
  The string is traversed only once, and each index is pushed onto and popped from the stack at most one time.

- **Space Complexity:** **O(n)**
  
  In the worst case, the stack may store all the opening parentheses, requiring extra space proportional to the length of the input string.

---

## Project Structure

```text
Moglix_assignment/
│── assignment.py
│── README.md
```

---

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/jarvisz4/Moglix_assignment.git
```

2. Move to the project directory:

```bash
cd Moglix_assignment
```

3. Run the program:

```bash
python assignment.py
```

---

## Sample Output

```text
2
4
0
```

---

## Author

**Yash**

GitHub: https://github.com/jarvisz4
