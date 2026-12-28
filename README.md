**English** · [Русский](README.ru.md)

# Morfeusz in Rust

Analyse Polish words and generate inflected forms with the official SGJP
binary dictionaries. For example, the analyzer maps **zażółć** to the lemma
**zażółcić** and identifies the second-person singular imperative. The
generator can go back from that lemma and grammatical tag to the original word.

This is an independent Rust port of [Morfeusz](https://morfeusz.sgjp.pl/)
by SGJP and IPI PAN. The Rust core uses only the standard library.
The project compared the analyzer's output with the [C++ implementation](https://github.com/sgjp/morfeusz)
across **113,290,407 interpretations** in four Polish corpora. The recorded
outputs matched byte for byte. The scope and performance costs are below.

[CLI tests](cli/tests/cli_smoke.rs) · [Python bindings](python/README.md) · [Corpus comparison](morfeusz-rs/tests/diff_corpus/corpora_diff.sh)

I [cached dictionary settings and simplified word lookups](https://github.com/gulldan/morfeusz-rs/commit/4ad438f88a4e498d66242cc1f29f5fd90aaf546a)
to avoid repeating the same work for every token.

## Try the CLI with an included test dictionary

Use a stable Rust toolchain and a native C build toolchain. This test builds
the analyzer and checks the output for the digit `7` using a
[small binary fixture](morfeusz-rs/tests/fixtures/binary/). It needs no full
SGJP dictionary or C++ checkout.

```sh
git clone https://github.com/gulldan/morfeusz-rs.git
cd morfeusz-rs
cargo test --locked -p morfeusz-cli --test cli_smoke analyzer_binary_prints_legacy_rows
```

Look for a passing test. The [assertion](cli/tests/cli_smoke.rs) checks the
row `[0,1,7,7,dig,_,_]` followed by a blank line.

## Analyse Polish text

Obtain the `morfeusz2-dictionary-sgjp` dictionaries from the
[Morfeusz project](https://morfeusz.sgjp.pl/). Place `sgjp-a.dict` (analysis)
and `sgjp-s.dict` (generation) in a directory named `dict` at the repository root.
The test fixtures cover a few special cases. Use the full dictionaries for real text.

```sh
cargo build --locked --release -p morfeusz-cli
printf 'Ala ma kota\n' | ./target/release/morfeusz_analyzer --dict sgjp --dict-dir ./dict
printf 'zażółcić\n' | ./target/release/morfeusz_generator --dict sgjp --dict-dir ./dict
```

The analyzer reads one line at a time. It can return multiple interpretations
for a word. Add `--threads 0` to use all available worker threads.
Serial mode uses less memory.

## Python

The package name is `morfeusz2-rs`. The import name is `morfeusz2_rs`, so
it can coexist with the official `morfeusz2`. To install from this checkout
with [uv](https://docs.astral.sh/uv/), run the following from the repository root.

```sh
uv venv --python 3.12
uv pip install ./python
```

Save this as `example.py`. On macOS or Linux, run
`uv run --no-project --python .venv/bin/python python example.py`. On Windows,
use `.venv/Scripts/python.exe` as the interpreter path.

```python
import morfeusz2_rs as morfeusz2

m = morfeusz2.Morfeusz(dict_name="sgjp", dict_path="./dict")
print(m.analyse("zażółć"))
```

The [SGJP integration test](python/tests/test_real_sgjp.py) checks that
the analysis includes this interpretation. The first two numbers identify
the start and end nodes in the analysis graph.

```text
(0, 1, ("zażółć", "zażółcić", "impt:sg:sec:perf", [], []))
```

The same test checks generation using the tag ID for `impt:sg:sec:perf`.
Results can vary with the dictionary edition.

- [Release v1.99.15](https://github.com/gulldan/morfeusz-rs/releases/tag/v1.99.15)
  includes CPython 3.9+ abi3 wheels for Linux x86_64 and arm64, macOS arm64
  and Windows x86_64, plus a source archive. To use a downloaded wheel,
  pass its path to `uv pip install`.
- [Python build settings](python/pyproject.toml) use maturin. To build wheels
  locally, run `uvx maturin build --release -m python/Cargo.toml`. For editable
  installs, activate the environment, enter `python/` and run
  `uvx maturin develop --release`. Free-threaded CPython 3.14t requires
  a wheel built for that interpreter.
- `analyse()` releases the Python interpreter lock while Rust performs the
  analysis. Give each thread its own `Morfeusz` instance. For multiple texts,
  `analyse_many(texts)` returns one list per input in the original order.

## Compatibility and project layout

| Interface | What to inspect |
| --- | --- |
| [Rust core](morfeusz-rs/) | Binary dictionary reader, VLength1/VLength2 automata, segmentation rules, case tables, inflection graph and analysis cache |
| [CLI](cli/) | `morfeusz_analyzer` and `morfeusz_generator` with [command-line tests](cli/tests/cli_smoke.rs) |
| [Python](python/) | Analysis tuples, generation, graph and tag expansion, `_Morfeusz`, `MorphInterpretation`, `IdResolver` and `ResultsIterator`. See [parity tests](python/tests/test_python_parity.py). |
| [C ABI](capi/include/morfeusz2_c.h) | Legacy `libmorfeusz2` interface and [link tests](capi/tests/c_link_smoke.rs) |
| [C++11 wrapper](capi/include/morfeusz2.h) | Source compatibility for instance creation, iteration, generation, IDs, metadata, options and dictionary search paths. See the [header tests](capi/tests/header_contract.rs). |
| [Service](service/) | One JSON record per line over standard input and output |
| [Builder](builder/) | Dictionary-building tools used by the tests |

The corpus comparison covers **analyzer output**. Generation and API behavior
have separate [generator fixtures](tests/generator/) and integration tests.
Check application-specific calls and dictionary versions before migrating.
The original C++ code and complete SGJP dictionaries are separate downloads.

## Recorded results

The four inputs were a sample from the National Corpus of Polish (8,964 lines),
Polish MS MARCO (300,000), Polish C4 (400,000) and Polish Wikipedia
(`wikimedia/wikipedia`, 20231101.pl, 1,500,000). The timing tables cover the
last three. The reference machine had an AMD Ryzen 9 7950X, 16 cores, 32 hardware
threads and 124 GiB RAM. These are historical measurements on that host.

<details>
<summary>CLI throughput, peak memory and output comparison</summary>

The C++ build used `-O3 -DNDEBUG`. The Rust release build used thin LTO,
profile-guided optimization and mimalloc. Timing runs sent output to
`/dev/null`. Separate runs compared full output. Parallel runs use more
memory because each worker has its own state and cache.

| corpus (lines)   | stack              | time   | lines/s | vs C++ | peak RSS | output |
|------------------|--------------------|--------|---------|--------|----------|--------|
| msmarco (300k)   | C++ `-O3`          | 34.37s | 8,729   | 1.00x  | 34.3 MB  | reference |
|                  | Rust, 1 thread     | 10.78s | 27,832  | 3.19x  | 44.9 MB  | identical |
|                  | Rust, 32 threads   | 2.16s  | 139,192 | 15.95x | 418.8 MB | identical |
| c4pl (400k)      | C++ `-O3`          | 23.04s | 17,361  | 1.00x  | 79.2 MB  | reference |
|                  | Rust, 1 thread     | 8.71s  | 45,928  | 2.65x  | 74.9 MB  | identical |
|                  | Rust, 32 threads   | 1.92s  | 208,058 | 11.98x | 452.8 MB | identical |
| wiki_pl (1.5M)   | C++ `-O3`          | 54.84s | 27,352  | 1.00x  | 35.3 MB  | reference |
|                  | Rust, 1 thread     | 20.30s | 73,898  | 2.70x  | 52.9 MB  | identical |
|                  | Rust, 32 threads   | 7.47s  | 200,754 | 7.34x  | 354.8 MB | identical |

</details>

<details>
<summary>Python throughput on 200,000 lines per corpus</summary>

With the tuples from `analyse()` serialized to standard output, the project
reported these measurements for the release build of the PyO3 extension.

| corpus  | time   | lines/s | peak RSS | output |
|---------|--------|---------|----------|--------|
| msmarco | 28.21s | 7,090   | 207.0 MB | identical |
| c4pl    | 15.15s | 13,198  | 162.7 MB | identical |
| wiki_pl | 13.74s | 14,554  | 137.9 MB | identical |

The loop below still built Python tuples but skipped serialization.

| corpus  | time   | lines/s |
|---------|--------|---------|
| msmarco | 13.06s | 15,314  |
| c4pl    | 7.66s  | 26,096  |
| wiki_pl | 6.90s  | 28,979  |

On the reported workloads, `analyse_many` ran about 2.3–3.1× faster than the
serial loop with the interpreter lock. On free-threaded CPython 3.14t,
50,000 C4 lines took 0.46 s in a batch and 3.0 s serially. The
[parallel check](morfeusz-rs/tests/diff_corpus/py_parallel_check.py)
checks ordering and equality before timing.

</details>

## Repeating the corpus comparison

Build the Rust CLI as above. Build the original C++ tools separately and
put `morfeusz_analyzer` and `morfeusz_generator` in `build-cpp-ref-O2/`.
Put both SGJP files in `/tmp/bench/`. The download script writes large
corpora there. Its Wikipedia output is called `wiki.txt`, labeled `wiki_pl`
in the historical tables.

```sh
uv run --with huggingface-hub --with pyarrow python morfeusz-rs/tests/diff_corpus/download_corpora.py
bash morfeusz-rs/tests/diff_corpus/corpora_diff.sh /tmp/bench nkjp msmarco c4pl wiki
RUST_THREADS=0 bash morfeusz-rs/tests/diff_corpus/corpora_diff.sh /tmp/bench nkjp msmarco c4pl wiki
```

Check that downloads succeeded and every requested row has a nonzero count.
The script can skip missing inputs. The [PGO build script](morfeusz-rs/tests/diff_corpus/pgo_build.sh)
is an optional step for performance comparisons. Review its local paths and
training inputs first, including `/tmp/bench/pgo_train.txt` and `/tmp/pgo`.

## Attribution and licensing

The original algorithm, tagset and dictionaries are the work of SGJP
(*Zespół Słownika gramatycznego języka polskiego*) and IPI PAN.
[Upstream source](http://git.nlp.ipipan.waw.pl/SGJP/Morfeusz) ·
[GitHub mirror](https://github.com/sgjp/morfeusz). This independent port
has no affiliation with or endorsement from SGJP.

The dictionaries retain their own SGJP licenses. This repository's
[License.txt](License.txt) contains a placeholder. Confirm the terms of use
for the Rust port before redistributing it.
