# Japanese Sentence Segmenter: Trie Dictionary

A Japanese dictionary lookup built on a trie. Type Japanese and the page lists every dictionary word your input starts with, found in one walk down the trie: 日本語学校 gives 日本語学校, 日本語学, 日本語, 日本 and 日, longest first. A second mode lists the words that *start with* what you typed (たべ gives 食べ物, 食べる, 食べ過ぎる…), ranked by how common they are.

Final project for CSC 212 (Data Structures and Abstractions), University of Rhode Island, Fall 2026. The project started as a full sentence segmenter (`docs/PLAN.md`) and was scoped down to this dictionary (`docs/PLAN-dictionary.md`); the data structure, baselines, benchmarks and tests are at the depth planned for the segmenter.

## Overview

- **Data:** JMdict, about 219,000 entries and 500,000 keys (every kanji spelling and reading), with pitch accent from Kanjium.
- **Data structure:** a trie over Unicode code points, written in C++17. Each node stores the indexes of the entries whose spelling ends there.
- **Queries:** common-prefix search (every word the input starts with, in one walk) and predictive search (every word that starts with the input). Both are ranked by JMdict frequency tags.
- **Baselines:** a hash map and a sorted array with binary search, which answer the same queries with identical results.
- **Result:** scanning a 1-million-character novel corpus takes 201 ms with the trie, 668 ms with the sorted array and 6.4 s with the hash map. The trie uses the most memory (83 MiB, against 38 MiB for the sorted array).
- **Tests:** Catch2 tests for each component, including brute-force oracle tests on random dictionaries and an equivalence test across all three structures.
- **Interfaces:** a command-line lookup (`jss lookup`), an HTTP server with a JSON API (`jss_server`), and a search page with romaji input and a view of the trie walk.

## How it works

1. `data/build_dict.py` turns JMdict and Kanjium pitch data into `data/dict.tsv`: about 219,000 entries and 500,000 keys (kanji forms and readings).
2. The C++ loader reads it into a `vector<Entry>` and inserts every key into a **pointer trie** whose nodes store indexes into that vector.
3. **Common-prefix search** walks the trie once along the input and reports every node that ends a word. **Predictive search** walks to the prefix's node and collects its subtree with a DFS.
4. Results are ranked by JMdict priority tags (`ichi1`, `news1`, `nfXX`…).
5. `jss_server` loads the dictionary once and answers `GET /api/search`; the page in `web/` (plain JS) shows the results.

The trie is compared with a hash map (hashing every substring) and a sorted array with binary search, on the same queries. See `bench/README.md` and the figures in `docs/figures/`.

## Build and run

Requires CMake 3.25+, a C++17 compiler, and Python 3 for the data script. CMake downloads Catch2, cpp-httplib and nlohmann/json.

```sh
python data/build_dict.py                    # once: data/dict.tsv (downloads JMdict and Kanjium)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure   # tests
./build/jss lookup 日本語学校                 # command-line lookup
./build/jss_server                           # then open http://localhost:8080
```

`jss_server` takes `--dict`, `--web`, `--host` and `--port` (default `127.0.0.1:8080`; `--host 0.0.0.0` lets other machines connect). The dictionary loads in under a second in a Release build.

### Example

```
$ ./build/jss lookup 日本語学校
loaded 218995 entries, 499678 keys in 706 ms
== 日本語学校: 5 matches

日本語学校  (1 entry)
  日本語学校  【にほんごがっこう】  (JMdict 2689530)
    1. (n) Japanese language school (for non-native speakers)

日本語学  (1 entry)
  日本語学  【にほんごがく】  (JMdict 2259010)
    1. (n) Japanese linguistics

日本語  (1 entry)
  日本語  【にほんご [0]; にっぽんご [0]】  (JMdict 1464530)
    1. (n) Japanese (language)

日本  (1 entry)
  日本  【にほん [2]; にっぽん [3]】  (JMdict 1582710)
    1. (n) Japan

日  (4 entries)
  ...
```

The numbers in brackets are pitch accent downstep positions. On the page, the same query lists the same five words as cards and shows the trie walk 日 → 本 → 語 → 学 → 校, with a filled node wherever a word ends.

To reproduce the benchmarks: `python bench/fetch_corpus.py`, then `./build/jss_bench` and `python bench/plot.py` (needs matplotlib). Details in `bench/README.md`.

## API

```
GET /api/search?q=日本語学校&mode=prefix|predictive&limit=50
GET /api/health
```

The response lists the matches (`key`, `length`, `entries` with kanji forms, readings, pitch and senses), the trie walk (`path`, `walk_stopped`), and `total`. Katakana queries that find nothing are retried in hiragana. The full format is in `server/api.hpp`.

## Layout

| Folder | Contents |
| --- | --- |
| `core/` | C++ library: UTF-8, trie, dictionary loader, ranking, baselines |
| `cli/` | `jss lookup <word>` |
| `server/` | `jss_server` and the JSON API |
| `web/` | The page (HTML, CSS, plain JS; wanakana in `web/vendor/`) |
| `tests/` | Unit tests (Catch2) |
| `bench/` | Benchmark harness, corpus script, plot script |
| `data/` | Dictionary preprocessing; sources and licenses |
| `docs/` | Plans, AI usage log, figures |

## Data credits

Uses [JMdict](https://www.edrdg.org/jmdict/j_jmdict.html) (CC BY-SA 4.0, Electronic Dictionary Research and Development Group) and pitch accent data from [Kanjium](https://github.com/mifunetoshiro/kanjium). See `data/README.md`. Romaji input on the page uses [wanakana](https://github.com/WaniKani/WanaKana) (MIT), copied into `web/vendor/`. The benchmark text is seven public-domain novels by Natsume Sōseki from [Aozora Bunko](https://www.aozora.gr.jp/).
