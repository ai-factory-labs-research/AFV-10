# AFV-10 · What happens to row −2 when a matrix has only one row?

[Download the replay kit](./AFV-10-Replay.zip). Extract the archive and open the AFV-10 folder before running the commands below.

Eldar Pangani, Ai-Factory.labs · 23 December 2026 · [Read the study](https://ai-factory-labs.com/research/afv-10.html)

Suppose you ask for the second row from the end before you know the size of a matrix. Later you learn it has just one row. An [early change to SymPy](https://github.com/sympy/sympy/commit/bd32811a70c3e02fdcb4fae218b3ccf2e2927430) returned row zero. The [later revision](https://github.com/sympy/sympy/commit/4ba43e1d1565cc190f83333ccabc2eb333ed9267) raised IndexError.

We checked one changed implementation file per pull request in a fixed Python environment. The six recorded heads matched all 70 expectations. Relative to their bases, 44 cases improved and 26 stayed correct. These counts describe inputs. They do not measure the number of bugs, developer productivity or AI performance.

* Packaging [#1615](https://github.com/pypa/packaging/pull/1615), [#1623](https://github.com/pypa/packaging/pull/1623), [#1643](https://github.com/pypa/packaging/pull/1643) and [#1646](https://github.com/pypa/packaging/pull/1646) cover license expressions, distribution filenames, keywords and environment markers.
* SymPy [#31623](https://github.com/sympy/sympy/pull/31623) and [#31827](https://github.com/sympy/sympy/pull/31827) cover matrix indexing and NumPy conversions.

We wrote the primary probes after reading the descriptions, before inspecting the patches. The local freeze has no trusted timestamp. The expectations are our interpretations. For example, the strict ASCII rule follows the proposal in #1615. Its status as a standard requirement was [disputed](https://github.com/pypa/packaging/pull/1615#issuecomment-7563621034).

## One earlier revision, two questions

We chose the earlier revision after reading the [review discussion](https://github.com/sympy/sympy/pull/31623#issuecomment-7546259919). It passed 13 of the original 14 checks. The remaining check concerned the representation of an unresolved row. To see what users might actually get, we added 16 substitutions. The earlier revision fixed ten inputs and broke four that had worked. Two stayed correct. The later revision passed all 16. These four inputs expose one known issue. We excluded the extra grid from the 70.

## Recount the results offline

Run `python3 verify.py` from this directory with Python 3.12. No external packages or network required. The script verifies file hashes, compares both repetitions and checks that inputs and expectations match across revisions. Each row in observations.json holds input, expected value and observed value. The suffix x means the extra grid. The last digit identifies the run. See refs.json for commit IDs, blobs.json for paths and earlier.json for the older revision. SHA256SUMS checks consistency within this distribution. It does not authenticate its origin.

## Repeat the source experiment

This step executes public upstream code. Inspect the files first. Use a disposable Linux VM without credentials. Use CPython 3.12.16, packaging 26.4, SymPy 1.14.0, mpmath 1.3.0 and NumPy 2.3.5 installed together. The runner requires Git, GNU timeout, libseccomp, bubblewrap, unshare, user namespaces, /usr/lib and /usr/lib64. It mounts the installed Python environment read only. Do not disable isolation if your host lacks these features.

```sh
python3 -B kit/acquire.py
unshare -Urn python3 -B kit/execute.py
unshare -Urn python3 -B kit/earlier.py
python3 verify.py fresh
```

Acquisition needs network access unless you have preloaded the 13 exact files in src. Each file is checked against its Git blob ID. We used preloaded files for the publication rerun. The two runners produce 32 process records. This method does not rebuild entire repositories or reproduce upstream CI. We did not select changes by authorship. The study does not establish that any of these patches were written by an AI agent.

The public kit covers the primary study and the SymPy indexing follow-up. It excludes artificial controls, unrelated exploratory work and internal tooling.
