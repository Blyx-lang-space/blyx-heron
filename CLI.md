# Heron command-line demo 0.3.0

Download and extract the archive for your operating system. Run `./heron-demo` for the original project example. In PowerShell, use `.\heron-demo.exe`. [Verified native downloads](https://github.com/Blyx-lang-space/blyx-heron/releases/tag/cli-v0.3.0)

## Process a TSV file

```sh
./heron-demo --batch-file examples/window_sample.tsv
```

The TSV header names the required inputs. Extra columns are ignored and required columns can appear in any order. The executable prints a numbered receipt for each data row. Compare the sample output with `examples/batch.expected.tsv`. A malformed row is reported and later rows still run. The final exit status is 1 if any row failed. An unreadable file or invalid header gives exit status 2.

## Build from the repository

```sh
blyxc build workflow_cli.blyx -o demo-local
./demo-local --batch-file window_sample.tsv
```

On Windows compile to `demo-local.exe` and run `.\demo-local.exe`. The release uses the numerical Blyx toolchain, `blyxc 0.3.0`. Its Windows x64, Linux x64 and Apple Silicon macOS builds ran the original example and both header orderings. [Compiler inputs and release procedure](https://github.com/Rahulchaube1/blyxxxx/tree/ecosystem-v0.3.0/tools)
