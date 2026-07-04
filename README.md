# Time & Space Complexity Analysis

This repository contains Java examples demonstrating different types of Time and Space Complexities. Understanding these concepts helps in writing efficient algorithms that scale well with larger inputs.

## Summary Table

| Class Name | Time Complexity | Space Complexity | Description |
| :--- | :--- | :--- | :--- |
| **Linear_Complexity** | `O(n)` | `O(1)` | Single loop running `n` times. Executions grow linearly with input. |
| **Quadratic_Complexity** | `O(n²)` | `O(1)` | Nested loops where both outer and inner loops run `n` times. |
| **Seperate_Loops_Complexity** | `O(n)` | `O(1)` | Two independent loops running sequentially. Overall complexity remains linear. |

---

## 1. Linear Complexity (`O(n)`)
**File:** `Linear_Complexity.java`

In this program, a single `for` loop runs from `1` to `n`. The number of operations scales exactly with the value of `n` provided by the user.

### Code Snippet
```java
for (int i = 1; i <= n; i++) {
    System.out.println(i + " TIME COMPLEXITY ");
}