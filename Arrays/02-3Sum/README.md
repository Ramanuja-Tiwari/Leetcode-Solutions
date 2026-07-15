# 15. 3Sum

- **Difficulty:** Medium
- **Topic:** Arrays, Sorting, Two Pointers

## Problem Statement

Given an integer array `nums`, return all the unique triplets `[nums[i], nums[j], nums[k]]` such that:

- `i != j`
- `i != k`
- `j != k`
- `nums[i] + nums[j] + nums[k] == 0`

Return the solution set without duplicate triplets.

**Problem Link:** https://leetcode.com/problems/3sum/

---

## Approach

1. Sort the array.
2. Iterate through each element and treat it as the first element of the triplet.
3. Skip duplicate elements to avoid duplicate triplets.
4. Use two pointers:
   - `left` starts from `i + 1`
   - `right` starts from the end of the array
5. Calculate the sum:
   - If the sum is `0`, store the triplet.
   - Skip duplicate values for both pointers.
   - Move both pointers inward.
   - If the sum is less than `0`, move `left` forward.
   - If the sum is greater than `0`, move `right` backward.

This approach efficiently finds all unique triplets without using extra data structures like hash sets.

---

## Complexity Analysis

| **Time Complexity** | **O(n²)** |
| **Space Complexity** | **O(1)** |

---

## Concepts Used

- Arrays
- Sorting
- Two Pointers
- Duplicate Handling
- Two Sum Pattern

---

## Java Solution

The solution uses:
- `Arrays.sort()` for sorting.
- Two-pointer technique to search for valid pairs.
- Duplicate checks to ensure only unique triplets are added to the result.