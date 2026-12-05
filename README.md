<img src="assets/logo.png" width="112" height="112" alt="A painted bunting with a cobalt head, red breast and green wing.">

# Blyx Bunting

Publish a distribution as a standalone HTML table with interval labels, counts and meters. Reuse the same bin definitions in reports and tests.

A colored chart alone can hide values from people navigating with assistive technology. W3C’s table guidance pairs data cells with headers. Bunting emits row and column headers and prints the count alongside every meter. [W3C WAI, Tables with One Header](https://www.w3.org/WAI/tutorials/tables/one-header/)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-bunting](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-bunting.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-bunting)

## Editor extension

Install **RahulChaube.blyx-bunting** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-bunting-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/bunting#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-bunting-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-bunting-starter-0.1.0.zip)

## Install and run

Install the Blyx 0.2.1 compiler and a Rust toolchain with a host linker. Clone the versioned release, then run its small example and regression suite.

```sh
cargo install --locked --version 0.2.1 blyxc
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-bunting.git
cd blyx-bunting
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

Expected output from the small example

```text
2
2
2
```

## Publish a support-queue report

Group eight first-reply waits at 5, 10 and 20 minutes. The resulting HTML page opens offline and exposes intervals, counts and shares as a table. Every observation contributes to one row.

```sh
blyxc native-run project.blyx
```

Write the report to disk with `blyxc native-run project.blyx > report.html`, then open report.html in a browser.

View the generated [report.html](https://www.blyx-lang.space/framework-examples/report.html).

[Run the portable example in the browser](https://www.blyx-lang.space/play?example=package-bunting) · [Follow the handbook exercise](https://doc.blyx-lang.space/guide/bunting) · [Download the release](https://github.com/Rahulchaube1/blyx-bunting/releases/tag/v0.1.0)

## Use the framework in your own project

From the folder containing your entry file, clone the release into `vendor/bunting`.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-bunting.git vendor/bunting
```

```blyx
use vendor::bunting::bunting;

fn main() {
    let waits = [0, 4, 5, 8, 10, 12];
    let edges = [5, 10];
    println!(bu_count(waits, edges, 0));
    println!(bu_count(waits, edges, 1));
    println!(bu_count(waits, edges, 2));
}
```

Run `blyxc native-run main.blyx`.

Supply finite strictly increasing boundaries. A value exactly on a boundary belongs to the bucket above it. Bucket −1 counts missing or non-finite values. An empty boundary vector represents all finite values. The table generator validates boundaries before writing any markup. The caller supplies the HTML document around the table.

| API | Behavior |
| --- | --- |
| `bu_valid(edges), bu_bucket(edges, value)` | Check boundaries and locate the value by binary search. |
| `bu_count(data, edges, bucket)` | Count observations in one bucket. An invalid request returns −1. |
| `bu_table(data, edges)` | Write a captioned HTML table with explicit counts and meter values. Returns false for invalid boundaries. |

## Contribute

When opening an issue, include the smallest reproducing Blyx input, the compiler version and the output you expected. [Source and issues](https://github.com/Rahulchaube1/blyx-bunting/issues) · [Blyx community](https://www.blyx-lang.space/community)

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/bunting/verify_install.blyx
```

On success it prints `bunting: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 7 checks from your own Blyx test program, import `vendor::bunting::verification` and call `bunting_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `bunting_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::bunting::batch` and call `bunting_batch_record(row)` to apply `bu_bucket` to one tab-separated record. The columns, in order, are `edges`, `x`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/bunting/batch_cli.blyx -- vendor/bunting/batch_sample.tsv` from the extracted Nest package. The first line must match `bunting_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `edges, x`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `bunting_bind_columns(header)` once and pass the result to `bunting_bound_record(binding, row)` from `vendor::bunting::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/bunting/batch_cli.blyx -- vendor/bunting/window_sample.tsv` to try a reordered export.

[Native demo, downloads and TSV file input](CLI.md)

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
