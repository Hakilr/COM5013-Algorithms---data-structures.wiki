## Milestones to create
1. Core data structures
2. Interfaces (CLI and web)
3. Testing and benchmarks
4. Report, wiki and demo (due 10 Dec 2026, 2pm)


## Milestone 1: Core data structures

**#1 Card and Deck with hash map lookup** (feature)
Store cards in a `dict` keyed by ID for O(1) lookup. Validate blank fields and difficulty 1 to 3.
- [ ] Card class with validation
- [ ] Deck add, get, delete, edit
- [ ] Unit tests

**#2 JSON save and load** (feature)
Save the deck to a JSON file and load it back. Handle a missing or empty file.

**#3 Topic tree** (feature)
Group cards as topic > subtopic > card IDs for browsing.

**#4 CSV bulk import with hash set duplicate check** (feature)
Import cards from CSV. Skip invalid and duplicate rows and report them.

**#5 Trie prefix search** (feature)
Search cards by keyword prefix. Cost depends on the word length, not the deck size.

**#6 Min-heap revision scheduler** (feature)
Next card due comes from a min-heap. Right doubles the interval (max 30 days), wrong resets it to 60 s. Use lazy deletion.

**#7 Sorting algorithms** (feature)
Bubble, merge, quick (median-of-three) and counting sort. The app uses merge sort because it is stable.

**#8 Undo stack** (feature)
Undo the last recorded answer by restoring a snapshot of the card and scheduler state.

## Milestone 2: Interfaces

**#9 Command-line menu** (feature)
Add, edit, delete, search, sort, revise, undo, import.

**#10 Flask web interface** (feature)
Card list, search, sorting, revision page, add and delete.

**#11 "Did you mean?" suggestions using edit distance** (feature)
Dynamic programming, two rows, optional cut-off. Suggest only when a search finds nothing.

## Milestone 3: Testing and benchmarks

**#12 Add-card menu gave new cards no ID** (bug)
The helper that picked the ID had no `return`. Fixed with `deck.new_id()`. Regression test in `tests/test_cli_add_card.py`.


**#13 README gave the wrong benchmark command (python benchmarks/x.py)** (bug) 
Which fails because of the package imports. Changed to python -m benchmarks.benchmark_x in the README.

**#14 A spellcheck CLI test failed because the fake input() didn't print the prompt, so the test never saw it. This was a bug in the test, not the app.** (bug)

**#15 The optimisation benchmark showed json.dump (4.93 s) slower than the whole save_deck (3.67 s), which can't be true.** (bug)
Re-ran the benchmark after other programs were closed. It gave 2.92 s inside 3.16 s.

**#16 First-item pivot quick sort took 2.23 s on 5,000 sorted items.**
Median-of-three pivot: 16.59 ms.  

**#17 Adding n cards was O(n squared)** (bug, performance)
Each add rescanned the deck for the largest ID. 20,000 adds took about 20 s. Fixed with a running counter.

**#18 Web test failed although the app was correct** (bug, testing)
The test searched for text that the search box echoes back. Fixed the test.

**#19 Benchmarks** (testing, performance)
Time lookup, sorts, scheduler, search and edit distance. Save results in `benchmarks/results/`.

**#20 Speed up `Card.to_dict`** (performance)
Avoid `dataclasses.asdict`. About 4 times faster, about 15% off the total save time.

## Milestone 4: Report, wiki and demo

**#21 Write the 1,000-word report** (documentation)
Data structure choices, complexity, benchmarks, evaluation, Harvard references.

**#22 Wiki** (documentation)
Home, Getting Started, Data Structures and Algorithms, Design Decisions, Testing, Benchmarks, Development Log.

**#23 Prepare the in-class demo** (documentation)
10-minute demo and Q&A.

**#24 Submit to Turitin** (documentation)
Report, source code listing and the GitHub URL. Due Thu 10 Dec 2026, 2pm.