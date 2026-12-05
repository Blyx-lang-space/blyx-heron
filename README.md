<img src="assets/logo.png" width="112" height="112" alt="A blue heron folds its neck and points its golden bill forward.">

# Blyx Heron

Track one sensor feed’s accepted messages, duplicate sequence numbers, out-of-order arrivals and missed deadlines.

A replayed packet can make an idle sensor appear healthy if every arrival resets its last-seen timer. ROS 2 distinguishes delivery and deadline policies. Heron lets an application choose a freshness deadline and updates that timer only when it accepts a new sample. [ROS 2, Quality of service settings](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-heron](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-heron.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-heron)

## Editor extension

Install **RahulChaube.blyx-heron** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-heron-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/heron#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-heron-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-heron-starter-0.1.0.zip)

## Install and run

Install the Blyx 0.2.1 compiler and a Rust toolchain with a host linker. Clone the versioned release, then run its small example and regression suite.

```sh
cargo install --locked --version 0.2.1 blyxc
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-heron.git
cd blyx-heron
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

Expected output from the small example

```text
2
1
late
```

## Audit a sensor heartbeat trace

Replay sequence and local receipt-time pairs. The bundled trace contains a duplicate, a two-ID gap and one out-of-order delivery. You can feed your own two-column headerless trace into the same program.

```sh
blyxc native-run project.blyx
```

Try your own trace with `blyxc native-run project.blyx -- readings.csv`. Use one sequence number and receipt time per line, without a header.

Project output

```text
accepted=3
duplicates=1
out_of_order=1
skipped_ids=2
```

[Run the portable example in the browser](https://www.blyx-lang.space/play?example=package-heron) · [Follow the handbook exercise](https://doc.blyx-lang.space/guide/heron) · [Download the release](https://github.com/Rahulchaube1/blyx-heron/releases/tag/v0.1.0)

## Use the framework in your own project

From the folder containing your entry file, clone the release into `vendor/heron`.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-heron.git vendor/heron
```

```blyx
use vendor::heron::heron;

fn main() {
    let first = he_observe(he_start(), 10.0, 100.0);
    let next = he_observe(first, 13.0, 120.0);
    let repeated = he_observe(next, 13.0, 145.0);
    println!(at(repeated, 5));
    println!(at(repeated, 3));
    println!(he_status(repeated, 151.0, 30.0));
}
```

Run `blyxc native-run main.blyx`.

Maintain one state per sensor. Use a monotonically increasing integer sequence and a monotonic local receipt clock in milliseconds, both at most 2^53−1. Reset the state when the sensor restarts or its sequence wraps. The gap counter records skipped IDs at acceptance time. Late arrivals do not reduce it. This release monitors application data and exposes its state to the host.

| API | Behavior |
| --- | --- |
| `he_start(), he_observe(state, sequence, receipt_ms)` | Initialize or update [last sequence, last receipt, accepted, duplicates, out of order, skipped IDs]. |
| `he_age(state, now)` | Return milliseconds since the latest accepted observation, or −1 when unavailable. |
| `he_status(state, now, deadline)` | Return unseen, current, late or invalid. A reading remains current exactly at its deadline. |

## Contribute

When opening an issue, include the smallest reproducing Blyx input, the compiler version and the output you expected. [Source and issues](https://github.com/Rahulchaube1/blyx-heron/issues) · [Blyx community](https://www.blyx-lang.space/community)

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/heron/verify_install.blyx
```

On success it prints `heron: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 6 checks from your own Blyx test program, import `vendor::heron::verification` and call `heron_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `heron_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::heron::batch` and call `heron_batch_record(row)` to apply `he_age` to one tab-separated record. The columns, in order, are `state`, `now`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/heron/batch_cli.blyx -- vendor/heron/batch_sample.tsv` from the extracted Nest package. The first line must match `heron_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `state, now`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `heron_bind_columns(header)` once and pass the result to `heron_bound_record(binding, row)` from `vendor::heron::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/heron/batch_cli.blyx -- vendor/heron/window_sample.tsv` to try a reordered export.

[Native demo, downloads and TSV file input](CLI.md)

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
