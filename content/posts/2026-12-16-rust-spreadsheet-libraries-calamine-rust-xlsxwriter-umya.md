---
title: "calamine vs rust_xlsxwriter vs umya-spreadsheet in 2026: Reading and Writing XLSX in Rust Without Excel"
date: "2026-12-16"
description: "calamine reads 25 spreadsheet formats but cannot write; rust_xlsxwriter writes Excel-grade styled workbooks but cannot read; umya-spreadsheet does both. Real code for all three, crate versions, download counts, and the feature flags that bite."
tags: ["rust", "excel", "xlsx", "spreadsheets", "crates"]
draft: false
cover: "/img/screenshots/umya-spreadsheet-excel.jpg"
---

Finance sends you a workbook. Operations wants one back. Your service is written in Rust, and the internet's answer to "read an Excel file" is `openpyxl` — which means shipping a Python sidecar, or rewriting the job in Rust and discovering that the three Rust spreadsheet crates are not three versions of the same thing. One is **read-only**. One is **write-only**. One does both and is the youngest of the three.

That asymmetry decides most of the choice before you look at a single benchmark: **calamine** (23.57M downloads) reads 25 spreadsheet formats and refuses to write any; **rust_xlsxwriter** (8.85M downloads) writes workbooks with real Excel fidelity and refuses to read; **umya-spreadsheet** (1.82M downloads) reads and writes `.xlsx` and is the only one of the three you can use to modify an existing file in place.

## TL;DR — the verdict before the details

- **calamine 0.40.0** for anything read-only: 23.57M downloads, last release 2026-12-07, and it handles `.xlsx`, `.xlsm`, `.xlsb`, `.xls`, `.ods` and more behind one API. If your job is "load the sheet, iterate rows, insert into Postgres", stop reading here.
- **rust_xlsxwriter 0.106.0** for generation: formatting, formulas, merged cells, images, conditional formats, autofilters, and a `constant_memory` mode for very large sheets. It is the Rust port of Python's XlsxWriter by the same author, so the feature list is not an accident.
- **umya-spreadsheet 3.1.1** for read-modify-write round trips — open a customer's file, change three cells, save it back. Note that the newest published version is `4.0.0-beta.1`, so `cargo add` will still resolve to 3.1.1.
- **Two crates are a valid answer.** calamine to read plus rust_xlsxwriter to write is a common production combination, and both are MIT-licensed with active commits in December 2026.

My blunt take: **calamine + rust_xlsxwriter unless you must preserve an existing workbook's formatting**, in which case only umya can do the job.

## The Three-Way Comparison

| | **calamine** | **rust_xlsxwriter** | **umya-spreadsheet** |
|---|---|---|---|
| GitHub stars | **2,493** | 607 | 497 |
| Last push | 2026-12-07 | **2026-12-14** | 2026-12-11 |
| Latest stable version | 0.40.0 | 0.106.0 | 3.1.1 (`4.0.0-beta.1` published) |
| crates.io downloads | **23,573,025** | 8,853,793 | 1,818,137 |
| Can read | **yes** (25 formats) | no | yes (`.xlsx`) |
| Can write | no | **yes** (`.xlsx`) | yes (`.xlsx`) |
| Formats | xlsx, xlsm, xlsb, xls, ods, plus 20 more | xlsx only | xlsx only |
| Modify existing file in place | no | no | **yes** |
| Formulas | read cached values | **write** formulas + cached result | both |
| Styling / conditional formats | n/a (read-only) | **extensive** | moderate |
| Charts & images | read raw image data (`picture` feature) | charts, images, textboxes | charts, images |
| Large-file mode | streaming row iteration | **`constant_memory`** | `lazy_read` |
| Password-protected files | n/a | write protection | read/write with password |
| License | MIT | MIT OR Apache-2.0 | MIT |

## Decision Matrix: Pick in Ten Seconds

| Your situation | Use | Why |
|---|---|---|
| Import a customer's `.xlsb` into a database | **calamine** | only crate here that reads `.xlsb` and `.xls` at all |
| Generate a 500k-row monthly report | **rust_xlsxwriter** + `constant_memory` | row-order streaming write, no OOM |
| Open a template, change a few cells, save | **umya-spreadsheet** | the only read-modify-write option |
| Produce a formatted invoice with logos and merges | **rust_xlsxwriter** | port of XlsxWriter, richest formatting |
| Mixed workload: read uploads, write exports | **calamine + rust_xlsxwriter** | two focused crates, both mature |
| Parse `.ods` from LibreOffice users | **calamine** | ODS support out of the box |
| Need dates as `chrono` types | **calamine** with `-F chrono` | feature is off by default |
| Need to read a password-protected workbook | **umya-spreadsheet** | password read/write support |

## calamine: The Reader That Refuses to Write

calamine's README is honest about its scope — read-only, by design. The canonical example deserializes rows into a tuple:

```rust
use calamine::{open_workbook, Error, Xlsx, Reader, RangeDeserializerBuilder};

fn example() -> Result<(), Error> {
    let path = format!("{}/tests/temperature.xlsx", env!("CARGO_MANIFEST_DIR"));
    let mut workbook: Xlsx<_> = open_workbook(path)?;
    let range = workbook.worksheet_range("Sheet1")?;

    let mut iter = RangeDeserializerBuilder::new().from_range(&range)?;

    if let Some(result) = iter.next() {
        let (label, value): (String, f64) = result?;
        assert_eq!(label, "celsius");
        assert_eq!(value, 22.2222);
        Ok(())
    } else {
        Err(From::from("expected at least one record but got none"))
    }
}
```

If you don't know the format ahead of time, `open_workbook_auto` picks the reader from the extension and gives you an enum of sheet data:

```rust
use calamine::{Reader, open_workbook_auto, Xlsx, DataType};

let mut workbook = open_workbook_auto(path).expect("Cannot open file");
if let Some(Ok(range)) = workbook.worksheet_range_at(0) {
    let cells = range.rows().flat_map(|r| r.iter().filter(|&c| c != &DataType::Empty)).count();
}
```

Three details that matter in practice:

- **All optional features are off by default.** `chrono` adds real date/time types; `dates` is a deprecated synonym you should not use in new code; `picture` exposes raw image data. Install with `cargo add calamine -F chrono`.
- **You get cached formula values, not the formula.** calamine reads what Excel last computed and stored. If a file was generated without cached values (some exporters skip them), the cell shows up empty and no error is raised.
- **Its own benchmark suite compares against `excelize` (Go), `ClosedXML` (C#) and `openpyxl` (Python)** on a 186 MB xlsx generated from the NYC 311 dataset — worth reading before you assume the Rust reader is automatically faster than the Go one.

## rust_xlsxwriter: Excel Fidelity, One Cell at a Time

rust_xlsxwriter is a port of Python's XlsxWriter by John McNamara, and it inherits that project's obsession with output fidelity. The README example shows the API shape: formats are objects, writes return `Result`, rows and columns are zero-indexed:

```rust
use rust_xlsxwriter::*;

fn main() -> Result<(), XlsxError> {
    let mut workbook = Workbook::new();

    let bold_format = Format::new().set_bold();
    let decimal_format = Format::new().set_num_format("0.000");
    let merge_format = Format::new()
        .set_border(FormatBorder::Thin)
        .set_align(FormatAlign::Center);

    let worksheet = workbook.add_worksheet();
    worksheet.set_column_width(0, 22)?;

    worksheet.write(0, 0, "Hello")?;
    worksheet.write_with_format(1, 0, "World", &bold_format)?;
    worksheet.write(2, 0, 1)?;
    worksheet.write_with_format(4, 0, 3.00, &decimal_format)?;
    worksheet.write(5, 0, Formula::new("=SIN(PI()/4)"))?;
    worksheet.write(7, 0, Url::new("https://www.rust-lang.org"))?;
    worksheet.merge_range(9, 0, 9, 1, "Merged cells", &merge_format)?;

    workbook.save("demo.xlsx")?;
    Ok(())
}
```

Install with `cargo add rust_xlsxwriter`. The feature you will actually need at scale is `constant_memory`:

```bash
cargo add rust_xlsxwriter -F constant_memory
```

In that mode rows are flushed to disk as you write them, which is the difference between generating a 1M-row export and being killed by the OOM killer. The trade-off is that you must write in row order and cannot go back to modify earlier cells — so compute totals first, or reserve the last rows for them.

What it gives you that calamine never will: number formats, borders, conditional formatting, data validation, autofilters, images, charts, text boxes, defined names, and worksheet protection. The documentation is a full book (the `rust_xlsxwriter` docs site mirrors the Python XlsxWriter guide, example by example), which is the practical reason to prefer it over rolling your own OOXML.

## umya-spreadsheet: The Read-Modify-Write Option

umya-spreadsheet is the only crate of the three that can open an existing `.xlsx`, change cells, and save the result without destroying the rest of the file. That capability alone justifies its existence, because the calamine-plus-rust_xlsxwriter combination can only build files from scratch.

Reading:

```rust
let path = std::path::Path::new("./input.xlsx");
let mut book = umya_spreadsheet::reader::xlsx::read(path).unwrap();
// lazy_read() defers worksheet parsing when you only touch a few sheets
let book_lazy = umya_spreadsheet::reader::xlsx::lazy_read(path).unwrap();
```

Editing and saving:

```rust
let mut book = umya_spreadsheet::new_file();
book.sheet_by_name_mut("Sheet1")
    .unwrap()
    .cell_mut("A1")
    .set_value("TEST1");
umya_spreadsheet::writer::xlsx::write(&book, std::path::Path::new("./out.xlsx")).unwrap();
```

It also handles password-protected workbooks (`writer::xlsx::write_with_password`, `set_password`), which neither of the other two does for reading. The README's screenshots are Excel windows showing what the library produced, which is the right way to demo a spreadsheet writer:

![Excel window showing a workbook produced by umya-spreadsheet](/img/screenshots/umya-spreadsheet-excel.jpg "umya-spreadsheet's own sample output opened in Excel")

**Version caution:** the newest version on crates.io is `4.0.0-beta.1` (published 2026-10-26) while the stable line is 3.1.1. `cargo add umya-spreadsheet` resolves to 3.1.1, and the README still documents `3.1.1` plus a `js` feature for WASM builds. If you want the 4.x beta, pin it explicitly and expect API churn — the cell API (`sheet_by_name_mut`, `cell_mut`) is the part most likely to move.

## Pitfalls That Bite in Production

**Date cells are serial numbers unless you enable `chrono`.** Excel stores dates as days since 1899-12-30. calamine returns `DataType::DateTime(f64)`; without the `chrono` feature you convert floats yourself, and an off-by-two error (the 1900 leap-year bug) is nearly guaranteed. Enable the feature and use the typed accessors.

**calamine will not tell you a formula was unevaluated.** It returns cached values. A workbook written by a script that never calculated formulas reads as blanks — no error, no warning, and your import silently loads zeros.

**`constant_memory` forbids random access.** In rust_xlsxwriter's streaming mode you cannot rewrite a cell you already wrote. Programs that compute a summary row at the top and fill it after the loop must be restructured.

**umya's beta is the default `max_version` in the API, not in cargo.** The crates.io metadata reports `4.0.0-beta.1` as the max version, which confuses tooling that reads the API; `cargo add` correctly picks 3.1.1. Do not copy a version string out of a dashboard.

**Reading a 186 MB workbook is not a parsing problem, it is a memory problem.** calamine's range has to fit in RAM unless you iterate carefully; umya's `lazy_read` helps for multi-sheet files. If you are near the memory ceiling, split the job by worksheet and stream into your database.

**`.xlsx` is a zip archive of XML, and `sheet1.xml` has a 1,048,576-row limit.** Every one of these crates enforces or hits that limit; plan chunked exports rather than one giant sheet, and prefer multiple sheets over one long one.

## Where This Sits in the Wider Spreadsheet Toolchain

The same three-way split — reader, writer, round-tripper — exists in every language, and the maturity ranking is not the same. Our [Ruby spreadsheet library comparison](../2026-11-24-ruby-spreadsheet-libraries-roo-caxlsx-writexlsx-spreadsheet/) shows `roo` and `caxlsx` playing exactly the calamine and rust_xlsxwriter roles, and the [Java Excel libraries comparison](../2026-08-28-java-excel-libraries-apache-poi-easyexcel-fastexcel-comparison/) is the long-running Apache POI versus EasyExcel fight over the same memory ceiling. If you are choosing a language for the job rather than a crate, the [cross-language spreadsheet generation guide](../2026-06-20-spreadsheet-generation-libraries-openpyxl-xlsxwriter-excelize-phpspreadsheet/) puts openpyxl, XlsxWriter, excelize and PhpSpreadsheet side by side.

## FAQ

**Can calamine write Excel files?**
No. calamine is read-only by design, and the maintainers have kept it that way. Use rust_xlsxwriter or umya-spreadsheet for output.

**Which crate should I use to modify an existing xlsx without losing its formatting?**
umya-spreadsheet. It reads and writes the whole workbook, so styles, merged cells and charts survive the round trip. Rebuilding the file with rust_xlsxwriter gives you a clean file, not the original one.

**How large a workbook can rust_xlsxwriter handle?**
With the `constant_memory` feature, row-by-row streaming keeps memory flat, so the practical limit is disk and the 1,048,576-row sheet maximum rather than RAM. Without it, the whole workbook is held in memory until `save()`.

**Does calamine support `.xlsb` and `.ods`?**
Yes — 25 spreadsheet formats in total, including xlsx, xlsm, xlsb, xls and ods. That breadth is the single strongest reason to pick it for ingestion pipelines where users upload whatever their tool produced.

**Is `calamine` or `rust_xlsxwriter` faster?**
They do not do the same job, so the question does not have an answer. For reading, calamine's own benchmarks compare it against excelize, ClosedXML and openpyxl; for writing, rust_xlsxwriter's `constant_memory` mode is the performance feature, not a different crate.

**Are these crates pre-1.0, and will my code break?**
All three are pre-1.0: calamine at 0.40.0, rust_xlsxwriter at 0.106.0, umya at 3.1.1 with a 4.0 beta published. The first two ship often and document breaking changes per release; pin exact versions in `Cargo.toml` if you cannot absorb that cadence.

**What about charts — can calamine read them?**
Only raw picture data, via the `picture` feature. Charts are not parsed into a model. If you need to generate charts, that is a rust_xlsxwriter or umya-spreadsheet job.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "calamine vs rust_xlsxwriter vs umya-spreadsheet in 2026: Reading and Writing XLSX in Rust Without Excel",
  "description": "The three Rust spreadsheet crates compared: calamine reads 25 formats but cannot write, rust_xlsxwriter writes Excel-grade workbooks but cannot read, umya-spreadsheet does read-modify-write. Versions, downloads, code and pitfalls.",
  "datePublished": "2026-12-16",
  "dateModified": "2026-12-16",
  "author": {
    "@type": "Organization",
    "name": "OpenSwap Guide"
  },
  "publisher": {
    "@type": "Organization",
    "name": "OpenSwap Guide",
    "logo": {
      "@type": "ImageObject",
      "url": "https://hopkdj.github.io/openswap-guide/logo.png"
    }
  }
}
</script>

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
