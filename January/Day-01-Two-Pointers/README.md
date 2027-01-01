# Day 01 — Two Pointers

**Date:** January 1, 2027  
**Topic:** Two pointers  
**Language:** Python 3

## Problem 1: Reverse an Array

Reverse the given array in-place using two pointers. Do not use Python's built-in `reverse()` method or slicing.

### Example

Input:
```python
[2, 4, 6, 8, 10]
```

Output:
```python
[10, 8, 6, 4, 2]
```

### Approach

- Set `left` to the first index and `right` to the last index.
- While `left < right`, swap the two elements.
- Move `left` one position forward and `right` one position backward.
- Stop when the pointers meet or cross.

### Complexity

- **Time:** O(n), because approximately half of the n elements are visited in swaps.
- **Auxiliary space:** O(1), because the array is reversed in-place.

## Problem 2

To be added after solving and testing the second challenge.
