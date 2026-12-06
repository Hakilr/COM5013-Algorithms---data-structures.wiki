# Benchmarks

**Machine:** HP Pavilion, Intel Core i5-7200U 2.50 GHz, 8 GB RAM, SSD, Windows 10, Python 3.13.7. Run on 30 November 2026.

Run with `python -m benchmarks.benchmark_<name>` and optionally `--quick` or `--large`. Result files are in `benchmarks/results/`.

## Lookup (hash map)

| Cards | Time per lookup |
|---|---|
| 1,000 | 133 ns |
| 1,000,000 | 465 ns |

A thousand times more data costs about 3.5 times more, which is close to constant.

## Sorting

| Test | Result |
|---|---|
| Bubble vs merge, 5,000 cards | 4.91 s vs 40.31 ms |
| Merge sort, 10× more data | ×13.4 (fits O(n log n)) |
| Quick sort on 5,000 sorted items | first pivot 2.23 s, median-of-three 16.59 ms |
| Counting vs merge, three values, 100,000 | 77.56 ms vs 1.01 s |
| Merge sort, 1,000,000 | 15.79 s |
| Quick sort, 1,000,000 | 9.03 s |
| Counting sort, three values, 1,000,000 | 682 ms |

## Scheduler (heap vs sorted list)

| Cards | Heap | Sorted list |
|---|---|---|
| 10,000 | 6.87 ms | 4.34 ms |
| 100,000 | 12.42 ms | 46.47 ms |
| 1,000,000 | 14.24 ms | 1.78 s |

The sorted list wins at small sizes because of low overhead, and loses badly as n grows.

## Search (trie vs scan)

The trie was 350 to 750 times faster than a linear scan. The cost is memory and build time: 325.9 MB and 9.45 s at 100,000 cards (159.58 s at 1,000,000).

## Edit distance

Words of 40 to 80 letters took 328.1 µs to 1.30 ms: doubling the length gave about 4× the time, as expected for O(m × n).

## Saving

At 1,000,000 cards, JSON save took 34.44 s and load took 10.53 s. Adding a `to_dict` fast path made that step about 4× faster, which improved the total save by about 15%, because that step was only about 5% of the work.