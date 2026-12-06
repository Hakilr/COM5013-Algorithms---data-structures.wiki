# Design Decisions

## Scenario

A GCSE Biology student with decks of hundreds to a few thousand cards, and a 1,000,000-card stress test. The most frequent actions in a session are looking a card up by ID and getting the next most urgent card. Sorting and saving happen occasionally.

## Choices and reasons

| Need | Chosen | Alternatives considered | Why |
|---|---|---|---|
| Lookup by ID | Hash map | BST, sorted array with binary search | Constant-time lookup, no ordering needed, IDs are unique |
| Prefix search | Trie | Hash map (exact match only), linear scan | Supports prefixes, and cost depends on word length, not deck size |
| Next card due | Min-heap | Sorted list, unsorted list | O(log n) insert, instead of O(n) for a sorted list |
| Undo | Stack | List with index tracking | Last in, first out matches "undo the latest answer" |
| Sorting | Merge sort | Bubble, quick | Guaranteed O(n log n) and stable |
| Storage | JSON | Database | Simple, readable, no set-up |
| Topics | Tree (topic, subtopic, cards) | Flat list | Matches the specification structure |

## Changes made because of testing and benchmarking

- **Card IDs:** finding the largest ID on every add made adding n cards O(n²). A counter in `Deck` makes it O(1).
- **Quick sort pivot:** a first-item pivot is O(n²) on sorted data (2.23 s for 5,000 sorted items). Median-of-three took 16.59 ms.
- **Counting sort:** added for fields with a few distinct values, such as difficulty. It was faster than merge sort on three values at 100,000 cards (77.56 ms against 1.01 s).
- **Edit distance:** added after a search that finds nothing gave no help to a user who mistyped.
