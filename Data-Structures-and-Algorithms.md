# Data Structures and Algorithms

n = number of cards, m = length of a search word, p = prefix length.

| Feature | Structure / algorithm | Where | Time | Notes |
|---|---|---|---|---|
| Lookup by ID | Hash map (`dict`) | `Deck` | O(1) average | Worst case O(n) if many collisions |
| New card ID | Counter | `Deck.new_id()` | O(1) | Replaced a rescan that made n adds O(n²) |
| Duplicate check on import | Hash set | importer | O(1) per row | |
| Prefix search | Trie | `TrieIndex` | O(p + s + k) | s = nodes under the prefix, k = results |
| Next card due | Min-heap | `Scheduler` | O(log n) insert and extract, O(1) peek | Lazy deletion for rescheduled cards |
| Undo | Stack | `UndoStack` | O(1) push and pop | Stores snapshots of card and scheduler state |
| Sort (used by the app) | Merge sort | `sorter.py` | O(n log n) | Stable, O(n) extra space |
| Sort (comparison) | Bubble sort | `sorter.py` | O(n²) | Kept to show the cost |
| Sort (comparison) | Quick sort | `sorter.py` | O(n log n) average, O(n²) worst | Hoare partition, median-of-three pivot, unstable |
| Sort (few distinct values) | Counting sort | `sorter.py` | O(n + k) | k = number of distinct values |
| "Did you mean?" | Edit distance (Levenshtein) | `spellcheck.py` | O(m × n) time, O(n) memory | Dynamic programming with two rows |

## Revision rule

- Correct answer: the interval doubles (maximum 30 days).
- Wrong answer: the interval resets to 60 seconds.
- Due time = now + interval. The card is put back into the heap with that due time.

## Edit distance

Edit distance is the smallest number of single-letter insertions, deletions or substitutions needed to turn one word into another. It is solved with dynamic programming: each table cell is built from three neighbouring cells, so each sub-problem is solved once. Only two rows are kept, so memory is O(n). An optional `max_distance` stops early when a word is clearly too far away.

Suggestions appear only when a search finds nothing. Short words (4 letters or fewer) allow 1 mistake, longer words allow 2. The vocabulary comes from the words in the deck.