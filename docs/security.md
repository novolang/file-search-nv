# Security: what a search takes from a tree, and the bound on each

A search reads a tree and its files, which someone else may have
written, with a pattern that a user typed.  The bounds on the shape of
the tree and on its ignore files are `file-walk-nv`'s
(its `docs/security.md`), and those on patterns and on the content of
one file are `text-search-nv`'s.  This page lists what the search of
many files adds, the bound on each, and the test in
`tests/hostile_tests.nv` that holds it.  No function ends the process.

## Untrusted input

| Input | Sender | Bound | At the bound | Test |
|---|---|---|---|---|
| A tree whose files all match | author of the tree, with the user's pattern | `max_hits` bounds the hits of a whole search, on one thread or shared as a quota between workers | the search ends and is `done` / `finished` | `a_tree_of_matches_is_bounded_on_one_thread_and_on_cells` |
| A file of any length with a match on every line | author of the file | as above, and each hit keeps at most `max_text` bytes | the search ends | `a_file_that_matches_everywhere_is_cancelled_within_a_bound` |
| A search the caller no longer wants (a changed query) | the user, typing | `cancel` stops every worker between two hits, two files, or 256 entries | answers when every worker has ended; hits not yet taken are dropped | `a_file_that_matches_everywhere_is_cancelled_within_a_bound`, and `a_cancelled_run_ends_within_a_bound_and_leaves_nothing_behind` (in `parsearch_tests.nv`: 100 runs, no descriptor or thread left) |
| Paths that cannot be read | author of the tree | a failure is kept as text, at most 100 of them, and counted | the search goes on | `only_a_hundred_failures_are_kept` (in `filesearch_tests.nv`) |
| Binary files | author of the tree | searched up to the piece that holds the NUL byte | not applicable | `binary_files_answer_no_text_after_their_nul_byte` |

## What the code can reach

The search reads directory listings, ignore files and the files it
searches; it writes nothing, starts no process and opens no network
connection.  `parsearch` uses the cells and channels the caller's run
holds, and starts no cell itself.  The package declares no foreign
function.
