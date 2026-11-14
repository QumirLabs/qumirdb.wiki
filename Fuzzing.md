# Fuzzing

Work in progress: PR #589. Issues found by fuzzing carry the `fuzz` label.

The libFuzzer targets in `fuzz/` feed arbitrary bytes to the SQL pipeline of
`qdb --sql`. An input that the engine rejects with a deliberate error (`std::runtime_error`, `TError`) is not a finding;
a crash, a sanitizer report (ASan, UBSan, LeakSanitizer), a hang or an escaping `std::out_of_range` is (`qdb` and `qdbd` print it as a plain error). The
scheduler queues and `qdbd` are not fuzzed.

| Target | Stages it runs | Data |
|---|---|---|
| `qdb_fuzz_parse` | lexer, parser, AST printer | none |
| `qdb_fuzz_plan` | + binding, decorrelation, optimizer passes, both EXPLAIN printers | Parquet schemas and footer statistics |
| `qdb_fuzz_vm` | + lowering, VM kernel compilation, a single-threaded run into a CSV sink | five-row Parquet tables |

Tables: every fixture table of `test/regtest/cases` and `fuzz/tables/*.json`
(ClickBench `hits`). A table name used by several suites gets the union of their
columns. Each target writes the tables as Parquet into a private temporary
directory at start (five rows, two rows per row group, a NULL in the last row
of each nullable column) and removes it at exit; a crash leaves it behind.

The plan and VM targets skip `CREATE MODULE` and `CREATE FUNCTION`: they would
compile Rust or Kumir code. The VM target does not run statements with more
than six table scans, whose cross products are slow by themselves. The LLVM JIT
backend is too slow for fuzzing and is not used.

Seeds: one file per distinct query of `test/regtest/cases`, TPC-H, TPC-DS and
ClickBench (`fuzz/fuzz_data.py corpus`, built as `build/fuzz/corpus`).
Dictionary: `fuzz/sql.dict`. `fuzz/qdb_fuzz_vm.options` raises the time and memory
limits of the VM target: compiling the kernels of a wide TPC-DS or ClickBench
query under ASan takes seconds and up to 2 GB.

## Local build and run (macOS)

Homebrew LLVM has libFuzzer; Apple clang does not. An empty build type keeps
asserts enabled, as in ClusterFuzzLite.

```sh
cmake -S . -B build-fuzz -G Ninja -DQDB_FUZZ=ON -DCMAKE_BUILD_TYPE= \
  "-DCMAKE_C_FLAGS=-O1 -g" "-DCMAKE_CXX_FLAGS=-O1 -g" \
  -DCMAKE_C_COMPILER=/opt/homebrew/opt/llvm/bin/clang \
  -DCMAKE_CXX_COMPILER=/opt/homebrew/opt/llvm/bin/clang++ \
  -DLLVM_DIR=/opt/homebrew/opt/llvm/lib/cmake/llvm
cmake --build build-fuzz
```

`QDB_FUZZ_SANITIZERS` (default `address,undefined`) instruments the engine and
Qumir; set it to `address` to fuzz past a known UBSan report.

```sh
mkdir -p corpus && cp build-fuzz/fuzz/corpus/* corpus/
build-fuzz/fuzz/qdb_fuzz_vm -dict=fuzz/sql.dict -max_total_time=300 corpus
build-fuzz/fuzz/qdb_fuzz_vm crash-<sha>        # reproduce one input
build-fuzz/fuzz/qdb_fuzz_plan -fork=8 -ignore_crashes=1 -max_total_time=600 corpus
```

## ClusterFuzzLite

`.clusterfuzzlite/` holds the build: `project.yaml` selects the Ubuntu 24.04
builder and runner images (`base_os_version`), because LLVM 22 and Arrow have
no Ubuntu 20.04 packages. `Dockerfile` installs the packages of the Linux CI
build; `build.sh` builds with the job's sanitizer, installs the `.oz` modules
into `$OUT/modules` and ships the shared libraries in `$OUT/lib` (the runner
image has none of them).

`.github/workflows/cflite.yml` runs on the master head only:

| Job | When | What |
|---|---|---|
| `gate` | nightly 01:00 UTC, or dispatch with mode `batch` | skips the batch while an issue with the `fuzz` label is open |
| `batch` | after the gate | ASan and UBSan builds, `fuzz-seconds: 3600` each, split over the three targets |
| `prune` | daily 05:00 UTC, or dispatch with mode `prune` | corpus minimisation, `fuzz-seconds: 600` |

The corpus lives in the private repository `QumirLabs/qumirdb-fuzz-corpus`
(`corpus/<target>/`); the secret `FUZZ_CORPUS_TOKEN` is a fine-grained token
with contents read and write on it. An empty repository is enough: the first
upload creates the branch `main`.

A finding fails the batch job, and `.clusterfuzzlite/report_finding.sh` files an
issue with the labels `bug` and `fuzz`: the reproducer (text and base64) and the
sanitizer stack. The crash artifacts stay on the run page. While that issue is
open, the gate skips fuzzing; closing it after the fix resumes the nightly runs.
