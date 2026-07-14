# 167. Two Sum II - Input Array Is Sorted

- **Difficulty:** Medium
- **Topic:** Arrays, Two Pointers

## Problem

Given a **1-indexed** array of integers `numbers` that is sorted in non-decreasing order, return the indices of the two numbers such that they add up to a specific target.

**Problem Link:** https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/

## Approach

Since the array is already sorted, use the **Two Pointer** technique:

1. Initialize one pointer at the beginning (`left`) and another at the end (`right`).
2. Compute the sum of the two elements.
3. If the sum equals the target, return the 1-based indices.
4. If the sum is greater than the target, move the `right` pointer left.
5. Otherwise, move the `left` pointer right.

## Complexity

- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

## Concepts Used

- Arrays
- Two Pointers
- Sorted Array