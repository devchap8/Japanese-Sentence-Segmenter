# Japanese Sentence Segmenter: Trie Dictionary Report

## 1. Problem

This project is a Japanese to English dictionary lookup built on a trie. You type a word in Japanese, and it lists every dictionary word that your input starts with, so typing 日本語学校 gives back 日本語学校, 日本語学, 日本語, 日本 and 日, which are all valid words. There is also a second mode that does the opposite and lists every word that starts with what you typed, so たべ gives 食べる, 食べ物, 食べ過ぎる and so on. The words are displayed in order of how common they are based on frequency tags.

The main users I had in mind are Japanese learners who are reading real text and run into a string of characters they can't break up. Japanese doesn't put spaces between words, so when you hit something like 日本語学校 the actual problem isn't just looking up a word, it's figuring out where the word ends and the next begins. A lookup that shows you every possible word starting at that point makes that a lot easier than guessing and checking one length at a time in a normal dictionary.

The reason this is a data structure problem is that the core query is "which dictionary keys are a prefix of this text", and in a real use case like scanning a page or a novel that query gets asked at every single position of a long text. With around 500,000 keys in the dictionary, the structure you use for that query greatly impacts the lookup time, which is what the evaluation section measures.

The project started out as a full sentence segmenter, which would have built a lattice of every possible word at every position and picked the best path through it with the Viterbi algorithm (the original plan is in docs/PLAN.md). Since I was working alone and was abroad from November 21 to December 5 in the middle of the schedule, I scoped it down to just the dictionary part on November 7 (docs/PLAN-dictionary.md), and cut the lattice, the Viterbi search, the deinflector and the accuracy evaluation that would have gone on top of it. The trie itself, the baselines, the benchmarks and the tests were all kept at the depth that was planned for the full segmenter, since those were the parts about the data structure anyway.

## 2. Design

### Data processing

The dictionary data comes from JMdict, with pitch accent data from Kanjium. A Python script, data/build_dict.py, combines them into one tsv, data/dict.tsv, with one fact per line (an entry line, then its kanji forms, readings and senses). The C++ loader reads that file into a vector of Entry structs and then inserts every spelling of every entry, meaning both the kanji forms and the kana readings, into the trie along with the entry's index in that vector. The full file ends up as 218,995 entries and 499,678 keys, and each spelling is only inserted once per entry so the same entry doesn't show up twice when a word is both a kanji form and a reading.

The trie doesn't store the entries themselves, only their indexes, so going from a match to the full entry is just one array access. Additionally, because the trie only deals with strings and ints, testing on its own with random dictionaries was much easier.

### The trie

Each edge in the trie is one Unicode code point (a char32_t), so one edge is one actual character, and 日本語 is three levels deep instead of nine like it would be if I walked UTF-8 bytes. Everything outside the trie, like the file, the HTTP query and the JSON, stays in UTF-8, and gets decoded to code points right before it goes into the trie.

The nodes are all stored in one vector of Node structs and point to each other by int index instead of by pointer, since the vector reallocates as it grows and a pointer would end up dangling while an index stays valid. It also means the root is always node 0. Each node has two vectors:

- children, a vector of (character, child index) pairs kept sorted by character, which gets searched with binary search
- entry_ids, the indexes of every entry whose spelling ends at that node, which is empty if no word ends there

I used a sorted vector for the children instead of a fixed size array because Japanese has tens of thousands of possible characters, so a fixed array per node would be huge and almost completely empty, and a sorted vector only stores the children that actually exist. entry_ids is a vector because of homographs, since several entries can have the same spelling (かみ can be 紙, 神 or 髪) and they all land on the same node.

Here is a small example, after inserting 日 (id 0), 日本 (id 1), 日本語 (id 2), 日曜 (id 3) and 本 (id 4) in that order. The node numbers are the order they were created in, and the children are sorted by character, which is why 曜 (U+66DC) comes before 本 (U+672C) even though 本 was inserted first.

```
node 0 (root, "")
├── 日 → node 1  "日"      ids [0]
│        ├── 曜 → node 4  "日曜"    ids [3]
│        └── 本 → node 2  "日本"    ids [1]
│                 └── 語 → node 3  "日本語"  ids [2]
└── 本 → node 5  "本"      ids [4]
```

### Key operations

Insert walks down from the root one character at a time, following existing children as far as the path already goes, and then creates one new node for each remaining character, putting each new child into the sorted position found by the binary search. At the end it adds the id to the last node's entry_ids.

Find does the same walk without creating anything, and returns the entry_ids of the node it ends on, or an empty vector if a child is missing along the way.

Common_prefix_search is the main query. It takes a text and a start position, walks down the trie one character of the text at a time, and every time it lands on a node with entry_ids it records a match along with its length. The important part is that as soon as there is no child for the next character it stops, because if 日本語学 isn't a path in the trie then no longer word starting with it can exist either. Walking 日本語学校 through the example trie above matches 日, 日本 and 日本語 and then stops at 学 since node 3 has no child for it.

Predictive_search walks down to the node for the prefix the same way find does, and then collects every word in the subtree under it with a pre-order depth first search using an explicit stack. The children are pushed onto the stack in reverse so the smallest character gets popped first, which means the results come out in code point order, making for easier testing. I used an explicit stack instead of recursion because recursion depth would be the same as the key length, and one of the tests inserts a 10,000 character key that could overflow the call stack with a recursive version.

### Ranking and other features

JMdict tags common words with priority tags like ichi1, news1 and nfXX, where nfXX is the word's frequency band in newspaper text. The ranking code turns these into one score where lower means more common. Common prefix results are shown longest first, and the homographs under each key are sorted by score. For predictive search, the results are sorted by score, then by length, then by code point. One thing that matters here is that the first k results from the trie are the first k in code point order, not the k most common, so to get the most common ones the server searches wide, ranks everything it found, and then cuts it down.

The trie is wrapped by a few smaller pieces. There's a command line lookup (jss lookup), an HTTP server (jss_server) for the web page, and a plain JavaScript web page frontend that shows the results as cards with readings, pitch accent and definitions, takes romaji input, and has a view that shows the walk down the trie one character at a time, with a filled in node wherever a word ends.

## 3. Analysis

### Trie

Insert is O(m log k), where m is the length of the word being inserted in characters and k is the number of children at a node, since each character takes one binary search over that node's children. On top of that, each new child that gets added costs O(k), because inserting into the middle of a sorted vector shifts everything after it. This is fine in practice because k is small almost everywhere except the root, which has thousands of children. Additionally, since Find performs the same walk, it has the same time complexity of O(m log k).

Common_prefix_search from one position is also O(m log k), where m is the number of characters walked before the search stops and k is the number of children at a node. M can never be more than the longest key in the dictionary, which is 37 characters, and in real text it's usually only 1 to 3, since most positions stop after a few characters when there's no matching child.  The size of the dictionary doesn't affect this directly, since the walk only depends on the text and on how many children a node has, but with bigger dictionaries each node is more likely to have a child, so it does have an impact.

Predictive_search is O(m log k + n), where m is the length of the prefix, k is the number of children at a node, and n is the number of nodes visited in the subtree under the prefix node. The first part is the walk down to the prefix and the second part is the DFS, which visits fewer nodes when the result limit stops it early.

### Baselines

The hash map baseline can't stop early like the trie can, because if 日本語学 isn't a key that doesn't tell it anything about whether 日本語学校 is, for example. So at every position it has to try every length from 1 up to the longest key, and each of those lookups has to hash a string of that length. That makes it O(m^2) per position in the worst case, where m is the length of the longest key (37).

The sorted array baseline uses the fact that all the keys starting with the same characters sit next to each other in the sorted array, so for each next character it binary searches for the smaller range of keys that still match. It does stop early when the range is empty, but each step is a binary search over a big range instead of over a few children, so it's O(m log n) per position, where m is the number of characters walked and n is the number of keys in the dictionary. That's why the sorted array gets a bit slower as the dictionary grows, while the trie's per step cost only depends on the number of children at a node.

For predictive search, the hash map has no order to use at all, so it has to scan every key and then sort the ones that match, which is O(n + k log k), where n is the number of keys in the dictionary and k is the number of matches. The sorted array does a binary search to find the first key with the prefix and then just walks forward, which is O(log n + k), where n is the number of keys in the dictionary and k is the number of results. This actually ends up being even faster than the trie. 

### Space

All three structures have a space complexity of O(T + N), where T is the length of all keys and N is the number of keys.However, because shared prefixes are only stored once, the trie has fewer nodes than there are key characters, but each node costs about 56 bytes compared to 4 bytes per character in the sorted array's strings. The trie has one node for every distinct prefix of every key, and each node has its own two vectors, so a node is 48 bytes before any of its heap storage, and most nodes also have their own small heap arrays for their children and ids. With the full dictionary that comes out to about 1.18 million heap allocations for the trie, compared to about 787 thousand for the sorted array, which keeps all of its items in one contiguous array (the strings inside each item are still separate allocations). This is the main weakness of this kind of trie.

## 4. Evaluation

### Setup

All of the benchmarks were run on a Release build with MSVC on my laptop. The text used for the main benchmark is seven novels by Natsume Soseki from Aozora Bunko, which comes out to about 1.13 million characters. Each measurement was repeated until it took at least 50 ms, and I kept the median of 5 runs. Memory was measured by replacing the global operator new and delete with versions that count the bytes requested, and the results from every structure were checksummed and compared so the benchmark would stop if any of the three ever disagreed with the others.

### Time vs. text length

![Common-prefix search time vs. text length](docs/figures/text_length.png)

All three structures grow linearly with the length of the text, which makes sense since each one does a fixed amount of work per position, and the difference is just how big that amount is. At 1 million characters the trie takes 201 ms, the sorted array takes 668 ms, and the hash map takes 6.4 seconds, so the trie is about 3.3 times faster than the sorted array and about 32 times faster than the hash map.

### Time vs. dictionary size

![Common-prefix search time vs. dictionary size](docs/figures/dict_size.png)

This one runs the search over a 100,000 character text using random subsets of the dictionary from 10% to 100% of the keys. The trie goes from about 10 ms to 19.6 ms and the sorted array goes from about 25 ms to 61 ms, but the number of matches found also goes up from about 54,000 to 140,000 over the same range, so a lot of that growth is just from bigger dictionaries finding more words and walking deeper, and the trie stays at roughly 3 times faster than the sorted array the whole way.

### Memory and build time

![Heap memory and build time](docs/figures/memory_build.png)

This shows the biggest flaw of the trie. With the full dictionary it uses 83 MB of heap, compared to 38 MB for the sorted array and 53 MB for the hash map, so it's about 2.2 times the size of the sorted array. Build time is close for all three, 224 ms for the trie, 197 ms for the sorted array and 129 ms for the hash map, and all of them are well under a second.

### Predictive search

![Predictive search time vs. number of results](docs/figures/predictive.png)

For predictive search the sorted array actually beats the trie, by about 1.4 to 2.7 times depending on how many results there are. For a prefix with about 220 results the trie takes 26 microseconds and the sorted array takes 16 microseconds, and with about 10,800 results it's 1.58 ms against 0.90 ms. The hash map stays around 24 to 27 ms no matter what, since it always scans every key.

### Discussion

The trie wins the main query for two reasons, it stops at the first character that doesn't match, and each step is a binary search over just a few children instead of over the whole dictionary. The hash map can't stop early so it ends up hashing up to 37 substrings at every position, and the sorted array does stop early but each step costs a binary search over a range that starts at 500,000 keys (about 19 comparisons). That's also why the trie depends so little on the dictionary size, since the walk is shaped by the text and not by how many keys there are.

Where the trie loses is memory and predictive search, and both come from the same thing, which is that its nodes are spread out across a big vector, each with its own small heap arrays. For predictive search, the sorted array's matches are all right next to each other in memory so it just reads forward through them and can make use of caching, while the trie's DFS jumps between nodes all over memory and has to rebuild each key as it goes. One fix for this is a double-array trie, which packs all the nodes into two flat int arrays, and that should cut the memory down a lot and make the walks more cache friendly. 

### Correctness

The trie and the baselines are tested with Catch2, and CI runs the full test suite on Ubuntu and macOS on every push. The tests include:

- Hand written cases for the trie, like an empty trie, homographs, a word that is a prefix of another word, a node with thousands of children, the whole code point range, and a very long key
- Oracle tests that build random dictionaries and check find, common_prefix_search and predictive_search against a brute force scan of a plain list of words at every position
- An equivalence test where the trie, the hash map and the sorted array all have to return the same results in the same order on random dictionaries and texts
- Loader tests on a small fixture file made of real entries copied from dict.tsv
- API tests for the server's JSON output, including invalid UTF-8 in the query

Before trusting the oracle tests, I checked them against deliberately broken versions of the trie and the sorted array, to make sure they would actually fail when something was wrong.

## 5. AI usage

I used Claude throughout the project and logged each use in docs/ai-log.md. I used it for the project plan, the build setup (CMake, Catch2 and CI), the UTF-8 decoder and encoder, the trie's tests, helping with the DFS half of predictive_search, the dictionary loader, the ranking, the two baselines, the benchmark harness and plots, the server and JSON API, and the web page. I wrote the trie myself, meaning insert, find, common_prefix_search, and most of the predictive_search.

Claude got a number of things wrong that I caught and fixed or rejected:

- The original plan picked jmdict-simplified as the data source, which drops the priority tags that the ranking needs, so I switched to the full JMdict XML.
- The first version of the data script crashed when printing Japanese on the Windows console, and reported that 16.4% of pitch keys didn't match when the real number was 0.7%.
- The first version of the trie tests missed reads past the end of the text, which I only found by running them against broken tries, so a test was added for it.
- It used Japanese characters in test names, which ctest on Windows can't run because the names get mangled, so I changed them to romaji.
- The ranking plan's list of "common" tags left out spec2, so I used JMdict's own definition instead.
- The first draft of the sorted array's build had a half finished workaround for inserting after building, which I replaced with a simple rule that it's built once and inserting after that throws. A deliberately broken sorted array also passed every test, because reading one past the end of a key returns U+0000, so a test with NUL characters was added to catch that.
- The first corpus of five novels only had 820,000 characters, short of the planned 1 million, so two more novels were added, and the first figures had gridlines drawn over the bars and a legend covering one of the lines.
- The first version of the web page overflowed on a phone sized screen

The main ways I stayed in charge were writing the trie myself, reviewing the plan and the code Claude wrote for the core pieces (the loader, ranking and baselines) after it was done, and relying on the oracle and equivalence tests as a check on everything, since if any of the structures or the loader were wrong, the tests would catch it no matter who wrote the code.

## 6. Contributions

This was a solo project, and working alone was approved by the instructor due to me being abroad for 2 weeks during the semester. The trie implementation, the decisions about what to keep or cut, the code review and the commits are all mine. Any AI help is described in the section above and logged in docs/ai-log.md.