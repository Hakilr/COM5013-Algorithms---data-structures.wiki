# Testing

Tests use `pytest`. Run them with:

```
python -m pytest
```

**Total: 333 test runs, all passing.**

| Test file | Covers |
|---|---|
| test_card.py | `Card` |
| test_deck.py | `Deck` |
| test_storage.py | Saving and loading JSON |
| test_topic_tree.py | `TopicTree` |
| test_importer.py | CSV import |
| test_trie_index.py | `TrieIndex` |
| test_sorter.py | Bubble, merge, quick and counting sort |
| test_heap.py | `MinHeap` |
| test_scheduler.py | `Scheduler` |
| test_spellcheck.py | Edit distance, suggestions, search prompt |
| test_web.py | Flask routes |

Edge cases covered include an empty deck, blank and zero values, duplicate IDs, a search with no match, undo with no history, and very large IDs.

## Bugs found and fixed

| Bug | How it was found | Fix |
|---|---|---|
| The add-card menu gave new cards no ID, because the helper had no `return`. | Reading `cli.py` while adding undo. No test caught it, because the CLI tests only covered helper functions. | Returned `deck.new_id()`. Added `tests/test_cli_add_card.py` (4 tests; 3 fail if the bug is put back). |
| Adding n cards was O(n²), because each add rescanned the deck for the largest ID. | The optimisation benchmark: 20,000 adds took about 20 s, against about 40 ms with a counter. | A running counter in `Deck`. |
| A web test failed although the app was correct. The test searched for text that the search box echoes back. | Running the web tests. | Fixed the test to check the full question text. |

## Lessons

Tests of helper functions alone missed a bug in the menu code, so each menu action now has a test that drives it. Benchmarks also found a real performance bug that unit tests could not.
