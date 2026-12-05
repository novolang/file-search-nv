# file-search-nv

Searches the files of a directory tree for literals or regular
expressions, as ripgrep (`rg`) does, and answers each match as a value:
its path, line, column and the text of its line.  A search runs one step
at a time on the caller's thread, so an event loop stays responsive, or
on worker cells whose hits the caller takes without waiting, so the
first hits show while the search runs; a run on cells is cancelled when
the query changes, and leaves no cell behind.

The walk is `file-walk-nv`'s (ignore files, hidden names, globs, types)
and the matcher is `text-search-nv`'s.  The package was written for the
`:grep` picker of the editor novim, which used to start `rg --vimgrep`
for each query.

## Install

```
novo pkg add file-search-nv
```

## Example

```novo
use filewalk
use textmatch
use filesearch

fn main() [io, fs]
    match textmatch.compile(textmatch.options(["TODO"]))
        Err(why) => eprintln(why)
        Ok(m) =>
            var s = filesearch.start(filewalk.config(["."]), m, textmatch.limits())
            while not filesearch.done(s)
                for h in filesearch.step(var s, 64)
                    println("${h.path}:${h.line}:${h.column}:${h.text}")
```

The hits come in the order of the walk, which is the order of a path
sort.  Each `step` searches at most the number of files it is given.

## The API by task

### Search on the caller's thread

`filesearch.start(cfg, m, lim)` makes a search of the files `cfg` walks
with the compiled matcher `m`; `filesearch.step(var s, max_files)`
answers the hits of the next files.  The search is over (`done`) at the
end of the walk, after `lim.max_hits` hits, or after `stop`.  A path the
walk could not read and a file that could not be read are kept, in rg's
words, by `errors` (at most 100 of them, and their number).
`start_with` takes a `filewalk.Lister` of the caller's own.

### Search on worker cells

```novo
use filewalk
use textmatch
use parsearch

fn grep_worker(arg: Int) -> Int [io, fs, ipc]
    parsearch.serve(arg)

fn main() [io, fs, ipc]
    match parsearch.start(filewalk.config(["."]), textmatch.options(["TODO"]), textmatch.limits(), 4)
        Err(why) => eprintln(why)
        Ok(r0) =>
            var run = r0
            for _i in 0..4
                parsearch.attach(var run, cell.spawn(grep_worker, parsearch.arg(run)))

            match parsearch.launch(var run)
                Err(why) => eprintln(why)
                Ok(_) =>
                    while not parsearch.finished(run)
                        for h in parsearch.poll(var run, 500)
                            println("${h.path}:${h.line}:${h.column}:${h.text}")

                    let _s = parsearch.finish(var run)
```

A library cannot start cells on a function its caller names, so the
caller writes the loop that starts them, on a named function of its own
that calls `parsearch.serve`.  `poll` never waits; an event loop calls
it once per tick.  The caller goes on polling until `finished`, or calls
`cancel`: a worker waits while the channel of hits is full, and only the
main cell empties it.  `cancel` stops every worker, drops the hits not
yet taken and joins the workers, and answers when none is left.  The
hits come in the order the workers find them.  `lim.max_hits` bounds the
hits of the whole run: the workers share it as a quota.  `parsearch.idle()`
answers a run that holds no search, for a caller that keeps its current
run in a variable from the start.

## Limits

- A hit keeps at most `max_text` bytes of its line (4 KiB by default),
  and a search answers at most `max_hits` hits (10,000).
- A file is read whole, or mapped from 1 MiB; a file that holds a NUL
  byte is searched up to the piece that holds it.
- `cancel` waits for each worker to finish the file it is searching;
  a worker looks at the stop mark between hits, between files and every
  256 entries of a directory.

[docs/security.md](docs/security.md) lists the inputs the search takes
from a tree and the bound on each.

## Tests

```bash
novo test tests/filesearch_tests.nv     # the search on one thread
novo test --no-leak-check tests/parsearch_tests.nv# the search on worker cells, cancelled
novo test --no-leak-check tests/hostile_tests.nv# trees written to make a search large
bash tests/coverage.sh                  # line coverage over src/
```

## Licence

Apache-2.0.
