# Hashing

## Intuition (Assume No Prior Knowledge)
Think of a hash table like a library index. Instead of scanning every book,
you jump straight to a section using a code (the hash).

## What Hashing Gives You
- Very fast average lookup, insert, and delete.
- Often turns O(n^2) nested loops into O(n).

## Core Concepts
- Hash function: maps key -> bucket index
- Collision: two keys map to the same bucket
- Collision handling: chaining (list) or open addressing (probe)
- Load factor: n / buckets, affects speed

## When To Use Hashing
- Membership checks (seen)
- Frequency counting
- Deduplication
- Pair sum / complement lookups

## Complexity
- Average: O(1) for lookup/insert/delete
- Worst-case: O(n) if many collisions

## Common Patterns

### Frequency Map
Count elements, characters, words.

### Complement Lookup
Store what you have seen; check for target - current.

### Grouping
Group anagrams, categories, or values by a key.

## Typical Interview Problems
- Two Sum
- Group Anagrams
- Longest substring without repeating characters
- First non-repeating character

## Pitfalls
- Using mutable keys (lists) as hash keys
- Assuming O(1) worst-case always
- Not updating counts correctly

## Quick Exercises
1. Count character frequencies in a string.
2. Find the first duplicate element.
3. Solve Two Sum in O(n).

## Practice Checklist
- Build frequency maps quickly
- Explain collisions and load factor
- Use hashing to avoid nested loops

## Worked Example (Two Sum)
Given nums = [2, 7, 11, 15], target = 9
1. Start with empty map.
2. At 2, need 7. Store 2 -> index 0.
3. At 7, need 2. Found in map.
Answer: indices (0, 1)
