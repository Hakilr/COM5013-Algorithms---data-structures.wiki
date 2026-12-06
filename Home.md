# Biology Revision App

A revision tool for **GCSE Edexcel Biology**, built in Python for COM5013 Algorithms and Data Structures (CW1, Bucks New University).

Students add flashcards (or bulk-import them from a CSV), search them, and revise them in a session where the card that is due soonest always comes up next. A correct answer pushes the card further into the future. A wrong answer brings it back within a minute.

The app has a command-line interface and a Flask web interface. The chosen data structures and algorithms were each benchmarked against alternatives, and the results are on these pages.

## Pages

- [Getting Started](Getting-Started): requirements and how to run the app
- [Data Structures and Algorithms](Data-Structures-and-Algorithms): what is used where, and its Big O
- [Design Decisions](Design-Decisions): why each choice was made
- [Testing](Testing): test summary and bugs fixed
- [Benchmarks](Benchmarks): measured results
- [Development Log](Development-Log): week-by-week progress

## At a glance

| Feature | Structure / algorithm |
|---|---|
| Find a card by ID | Hash map (`dict`) |
| Prefix search | Trie |
| Next card to revise | Min-heap |
| Undo last answer | Stack |
| Sorting | Merge sort (also bubble, quick and counting sort) |
| "Did you mean?" | Edit distance (dynamic programming) |
| Duplicate check on import | Hash set |
| Storage | JSON file |
