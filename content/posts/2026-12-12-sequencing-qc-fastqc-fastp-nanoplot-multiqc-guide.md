---
title: "FastQC vs fastp vs NanoPlot in 2026: The Sequencing QC Stack That Actually Scales"
date: "2026-12-12"
tags: ["bioinformatics", "genomics", "sequencing", "quality-control", "self-hosted"]
draft: false
cover: "/img/screenshots/sequencing-qc-stack.jpg"
description: "FastQC, fastp, NanoPlot and MultiQC compared for 2026: which read-QC tool belongs in a production sequencing pipeline, real install commands, and the traps that ruin your metrics."
---

A single NovaSeq X run costs more than most labs' entire compute budget for a year. If 12% of the reads in that run carry adapter dimers, or the R2 quality collapses after cycle 150 because of a bad flowcell, you find out **after** you have already paid for the sequencing. That is why read-level QC is the cheapest insurance in genomics — and why picking the wrong QC tool quietly costs you weeks of downstream rework.

The problem is that "QC tool" means three different things. FastQC inspects a finished FASTQ and tells you what is wrong. fastp inspects **and** fixes, in one pass, at C++ speed. NanoPlot is the long-read equivalent of the first. MultiQC is none of those — it collects everyone's output into one report your PI will actually read.

This guide breaks down the 2026 state of each tool, with real install commands, live repository data, a deployment recipe for a self-hosted QC service, and the interpretation traps that make people throw away good libraries.

## TL;DR: You probably need three of these, not one

- **Illumina short reads, production pipeline:** run **fastp** first (trimming + polyG + adapter detection + duplication estimate in one pass), then **FastQC** on the trimmed output as an auditable artifact. fastp's JSON feeds MultiQC directly.
- **Long reads (ONT, PacBio):** **NanoPlot** on the `sequencing_summary.txt` from the basecaller, plus `chopper`/`Filtlong` for length and quality filtering. FastQC on long reads produces nonsense per-base plots past the first few thousand bases.
- **Multi-sample projects (anything above ~4 samples):** **MultiQC** is not optional. One HTML report beats forty folders of `fastqc_report.html`.
- **If you only have budget for one thing to install today:** fastp. It answers 80% of the questions a FastQC report raises, and it produces a clean FASTQ instead of just a complaint.

## Comparison table (live repository data, December 2026)

| | **FastQC** | **fastp** | **NanoPlot** | **MultiQC** |
|---|---|---|---|---|
| Primary job | Read inspection report | Trim + filter + QC in one pass | Long-read QC plots | Aggregate many reports |
| Repo | `s-andrews/FastQC` | `OpenGene/fastp` | `wdecoster/NanoPlot` | `MultiQC/MultiQC` |
| Stars | 632 | 2,471 | 567 | 1,511 |
| Last push | 2026-12-09 | 2026-10-07 | 2026-11-10 | 2026-12-06 |
| License | GPL-3.0 | MIT | MIT | GPL-3.0 |
| Language | Java | C++ | Python | Python |
| Input | FASTQ (short reads) | FASTQ (short or long) | `sequencing_summary.txt`, FASTQ, BAM | Outputs of ~100 tools |
| Modifies data | No | **Yes** | No | No |
| Machine-readable output | `fastqc_data.txt`, zip | JSON + HTML | TSV + PNG/HTML | `multiqc_data.json` |
| Threading | 1 file per thread | Multi-threaded per file | Single file, vectorized | Single process |
| Typical runtime, 30× human WGS | ~25 min per file | ~6 min per file | minutes | seconds |

Two things jump out. First, **fastp is the fastest-moving and most-starred project of the four** despite doing more work per run, because it is a single C++ binary with no JVM startup cost. Second, FastQC at 632 stars is a reminder that citation counts and stars are unrelated — FastQC is in essentially every published pipeline since 2010 and still gets pushed to in December 2026.

## Decision matrix: what to run when

| Your situation | Use | Why |
|---|---|---|
| New Illumina library, unknown quality | fastp → FastQC | fastp fixes what FastQC would only flag |
| Clinical/regulatory deliverable needing a per-file audit trail | FastQC (raw) + fastp (trimmed) + MultiQC | FastQC HTML is the artifact reviewers recognize |
| ONT PromethION run, 40+ GB of reads | NanoPlot + Filtlong | Per-base quality plots only make sense for long reads here |
| 96-sample 16S batch | MultiQC over FastQC + fastp JSON | Nobody reads 96 separate HTML files |
| Ancient DNA / degraded samples | fastp with `--length_required 30` and no hard quality trim | Over-trimming destroys the damage profile |
| Amplicon panels with fixed primers | cutadapt (primer removal) then fastp | Adapter auto-detection mangles fixed primer sequences |

## FastQC — the reference implementation, still

FastQC has not changed its core algorithm in years, and that is the point. Its per-base sequence quality, per-sequence GC distribution, adapter content and overrepresented-sequence modules form a shared vocabulary: when a reviewer asks "what did the per-base content look like", they mean the FastQC plot.

```bash
# Debian/Ubuntu
sudo apt-get install fastqc

# Conda / micromamba (recommended for pinned versions)
micromamba install -c bioconda fastqc

# Run on a whole directory, 8 files in parallel
fastqc --threads 8 --outdir qc/raw --format fastq *.fastq.gz

# Machine-readable extraction for your own thresholds
unzip -p qc/raw/sample_R1_fastqc.zip sample_R1_fastqc/fastqc_data.txt \
  | grep -E "^Total Sequences|^%GC|^Sequence length"
```

**Where FastQC genuinely fails:** it reads a subsample of the first N sequences (default 100,000 in recent builds) and generalises. On a run where quality collapses at read 40 million, a leading-subset FastQC report can look perfectly healthy. Pair it with fastp's full-file duplication and quality-curve stats before you trust a clean report.

**Long reads:** FastQC's per-base modules assume uniform read length. On ONT data they produce a gradual quality decay that looks alarming and means nothing. Use NanoPlot instead.

## fastp — the one tool that earns its keep on every run

fastp replaced a shell script of cutadapt + Trimmomatic + a Python duplication estimator with one binary. Its adapter detection is the killer feature: it does overlap analysis between R1 and R2, discovers the actual adapter sequence present in your library, and reports it — which catches the library-prep kit swaps that otherwise show up as mysterious downstream mismatches.

```bash
micromamba install -c bioconda fastp

fastp \
  --in1 sample_R1.fastq.gz --in2 sample_R2.fastq.gz \
  --out1 trim/sample_R1.fq.gz --out2 trim/sample_R2.fq.gz \
  --detect_adapter_for_pe \
  --qualified_quality_phred 20 \
  --length_required 36 \
  --cut_tail --cut_tail_mean_quality 20 \
  --thread 16 \
  --json trim/sample.fastp.json \
  --html trim/sample.fastp.html \
  --report_title "sample / 2026-12-12"
```

The JSON is the important output — MultiQC parses it, and so can your own gate script:

```bash
# Fail the pipeline if the pass rate is below 70%
jq -r '.filtering_result.passed_filter_reads / .summary.before_filtering.total_reads' \
  trim/sample.fastp.json | awk '{ if ($1 < 0.70) exit 1 }'
```

**The fastp trap everyone hits:** `--cut_tail` with default settings is aggressive on libraries with genuinely decaying quality (older FFPE, some amplicon chemistries). You trim into the good data and wonder why variant allele fractions drift. Always compare `after_filtering` Q30 rates against `before_filtering` — if Q30 improves by less than a couple of points while you lost 20% of bases, you over-trimmed.

## NanoPlot — long-read QC without the short-read assumptions

NanoPlot takes the `sequencing_summary.txt` your basecaller already wrote and produces length, quality, and yield distributions that match how long-read data actually behaves.

```bash
micromamba install -c bioconda nanoplot

NanoPlot \
  --summary sequencing_summary.txt \
  --loglength \
  --plots hex \
  --N50 \
  --title "PromethION run 2026-12-11" \
  -o nanoplot/run1 \
  -t 8
```

If you only have FASTQ, `NanoPlot --fastq reads.fastq.gz` works but is far slower and loses channel-level information. Prefer the summary file when the basecaller still has it — a surprising number of labs delete it during cleanup and then cannot reproduce run-level QC.

Read N50 and mean quality **together**. A run with N50 of 18 kb and mean Q14 is worse than one with N50 of 11 kb at Q19 for most applications: the long reads will be discarded at the filtering step anyway. Set your filtering threshold from the quality distribution NanoPlot shows, not from a paper you read.

## MultiQC — the only tool your collaborators will read

MultiQC scans a directory tree, recognises the outputs of roughly a hundred tools by filename and content, and emits one self-contained HTML report plus `multiqc_data.json` and a machine-readable parquet/TSV bundle.

![MultiQC general statistics report showing grouped samples](/img/screenshots/sequencing-qc-stack.jpg "MultiQC general statistics table with grouped samples — the one view your collaborators will actually open")

```bash
micromamba install -c bioconda multiqc

multiqc . -o reports/ -n "project-2026-12" \
  --title "Batch 12 — read QC" \
  --force
```

Run it at the project root after every batch. The `--force` flag matters in cron contexts: without it, MultiQC refuses to overwrite and your scheduled job silently keeps serving last week's report.

### Self-hosted QC service with Docker

This compose file gives you a reproducible QC worker plus an nginx front end that serves the MultiQC reports over your internal network. The BioContainers images are the maintained upstream builds of these exact tools.

```yaml
services:
  qc-worker:
    image: quay.io/biocontainers/multiqc:1.30--pyhdfd78af_0
    container_name: qc-worker
    volumes:
      - ./data:/data
      - ./reports:/reports
    entrypoint: ["/bin/bash", "-lc"]
    command: >
      "fastp --in1 /data/raw/sample_R1.fastq.gz --in2 /data/raw/sample_R2.fastq.gz
       --out1 /data/trim/sample_R1.fq.gz --out2 /data/trim/sample_R2.fq.gz
       --detect_adapter_for_pe --thread 8 --json /data/trim/sample.fastp.json
       --html /data/trim/sample.fastp.html &&
       fastqc --threads 4 --outdir /data/qc /data/trim/*.fq.gz &&
       multiqc /data -o /reports -n batch.html --force"
    restart: "no"

  qc-web:
    image: nginx:1.27-alpine
    container_name: qc-web
    ports:
      - "8088:80"
    volumes:
      - ./reports:/usr/share/nginx/html:ro
    restart: unless-stopped
```

`docker compose up qc-worker qc-web` then browse to `http://your-host:8088/batch.html`. Schedule the worker with a systemd timer or a cron entry — the container exits cleanly after the report is written, so `restart: "no"` is correct here and prevents runaway loops.

## Where QC pipelines go wrong

1. **Comparing Q30 across tools.** FastQC, fastp and your instrument's RTA all define "Q30" over different read subsets. Pick one source of truth per project and never mix them in a table.
2. **Trimming before duplication analysis.** Duplication rate is a library-prep property. Trim first and you inflate it.
3. **FastQC on downsampled data, then trusting adapter content.** Adapter read-through appears in the tail of long inserts, not in the first 100k reads.
4. **Per-base sequence content "failures" that are just biology.** A biased first 12 bases in amplicon libraries is expected; FastQC flags it as a failure every time.
5. **Silent MultiQC staleness.** Always pass `--force` and assert the report mtime in your pipeline wrapper.
6. **Ignoring the summary file lifecycle.** Copy `sequencing_summary.txt` out of the instrument's output directory before cleanup, or your run-level QC is gone forever.

If you are wiring these into a scheduler, our guide to [genomics workflow pipelines with Nextflow, Snakemake and Cromwell](../2026-06-04-genomics-workflow-pipelines-nextflow-snakemake-cromwell-guide/) covers container pinning and per-process resources. For what to do after QC passes, see the [variant calling comparison with GATK, FreeBayes and bcftools](../2026-06-10-self-hosted-genomic-variant-calling-gatk-freebayes-bcftools/), and if your reads are long and noisy, the [metagenomics workflow guide](../2026-06-10-self-hosted-metagenomics-analysis-qiime2-kraken2-mothur/) shows how QC thresholds change the taxonomic profile.

## FAQ

### Do I still need FastQC if I run fastp?

Yes, for two reasons. fastp reports statistics, but FastQC's HTML report is the artifact reviewers, collaborators, and repository curators expect to see. More practically, FastQC reads files fastp did not write — including public data you download for reanalysis — and its overrepresented-sequence module catches contamination (PhiX, rRNA, vector) that fastp summarises but does not visualise.

### Can FastQC analyse long-read data?

It will run, and the output will mislead you. FastQC's per-base modules assume a roughly uniform read length, so Oxford Nanopore or PacBio data produces a smooth quality decay that looks like a failing run when it is simply the technology's error profile. Use NanoPlot for long reads; its length-weighted plots are designed for this.

### What is a realistic pass rate for fastp on human WGS?

Typically 92-98% of reads pass with the settings above on a good NovaSeq library. Below 85% usually means adapter contamination, a bad flowcell lane, or an accidentally included low-quality control sample. Investigate before trimming harder — aggressive trimming cannot recover reads that are garbage from cycle 10.

### How many reads do I need for FastQC to be trustworthy?

FastQC subsamples, so a 1-million-read file and a 400-million-read file produce comparably sized reports — but not comparably reliable conclusions about tail quality. For files above ~50 million reads, always cross-check the full-file quality curve from fastp or from the instrument's own metrics before declaring the run clean.

### Is there a use case where MultiQC is the wrong choice?

Yes: single-sample, single-tool debugging. MultiQC aggregates; if you are chasing one weird library, open `sample.fastp.html` directly. MultiQC becomes valuable from roughly four samples upward, or as soon as more than one tool contributes to the picture.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "FastQC vs fastp vs NanoPlot in 2026: The Sequencing QC Stack That Actually Scales",
  "description": "FastQC, fastp, NanoPlot and MultiQC compared for 2026: which read-QC tool belongs in a production sequencing pipeline, with real install commands and interpretation traps.",
  "datePublished": "2026-12-12",
  "dateModified": "2026-12-12",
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
