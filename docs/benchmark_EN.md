# Benchmark of ProfileMetaNanni 1.3.0: what was tested

This page says what was tested in the benchmark of version 1.3.0, with which versions and data, and where each table comes from. The benchmark is described in a Technical Note submitted to a journal. The earlier tests are listed at the end as separate evidence.

Italian version: [benchmark_IT.md](benchmark_IT.md).

## 1. In short

In the reported benchmark, ProfileMetaNanni completed both taxonomic profiling workflows for two salami samples and one kefir sample on a Windows 11 laptop with 32 GiB of physical RAM and an NVMe SSD. The WSL2 Linux process group was limited to 8 GiB, with swap disabled.

The benchmark has two separate experiments:

- **Experiment A, paired comparison on Google Colab.** It compares ProfileMetaNanni with the conventional command-line workflow on a high-memory machine. It measures the agreement of the profiles. It is not a low-memory test.
- **Experiment B, feasibility trials on the laptop.** It runs ProfileMetaNanni alone, with the memory limit above. It shows that the analyses complete within that limit.

Two things are not tested: a PC with 8 GB of physical RAM, and the conventional workflow within the 8 GiB limit.

MetaPhlAn and Kraken 2 with Bracken are two methods with different references and denominators. Their results are reported separately everywhere on this page.

## 2. Version of the program

| What | Value |
|---|---|
| Version | 1.3.0, build of 29 November 2026 |
| Commit | `4919b2e65134921787332e0bdb28bb771148d2de` |
| Tag | `v1.3.0`, on the same commit |
| Source at that commit | <https://github.com/GiampieroFederici/profilemetananni/tree/4919b2e65134921787332e0bdb28bb771148d2de> |
| How to check | `git rev-parse 'v1.3.0^{commit}'` must print the commit above |

This page was added after that commit. It changes no file of the program: the commit and the tag stay as they are.

In experiment B the engine was started from the command line (`pmn-motore esegui`), from a copy of the source at that commit. The installer and the windows of the app were not part of the benchmark.

## 3. Tools and versions

The versions are pinned in the lock files of the commit, in [`installer/lock/`](../installer/lock).

| Step | Tool | Version |
|---|---|---|
| Read trimming | fastp | 1.4.0 |
| Read quality reports | FastQC, MultiQC | 0.13.0, 1.35 |
| Host read removal | Bowtie 2, samtools | 2.5.5, 1.24 |
| Marker-gene profile | MetaPhlAn, with Bowtie 2 | 4.3, 2.5.5 |
| k-mer profile | Kraken 2, Bracken | 2.17.2, 3.1 |
| Public read retrieval (demonstration only) | SRA Toolkit | 3.4.1 |
| Several samples | R, vegan | 4.5.3, 2.7-5 |

## 4. Indexes and references actually used

| What | Used in the benchmark | Where |
|---|---|---|
| MetaPhlAn markers | `mpa_vJan25_CHOCOPhlAnSGB_202503` | both experiments |
| MetaPhlAn index as one file | conventional workflow only | experiment A |
| MetaPhlAn index in six parts | ProfileMetaNanni | experiments A and B |
| Kraken 2 database | full PlusPF of 26 June 2026 (`k2_pluspf_20260626`, archive MD5 `0e77cb8d6de14e083727555b6097d319`) | both experiments |
| Bracken | species level, 150 nt distribution, at least 10 reads; Kraken 2 confidence 0.5 | both experiments |
| Host references | pig Sscrofa11.1 (GCF_000003025.6) for salami; cattle ARS-UCD1.2 (GCF_002263795.1) for kefir; human GRCh38.p14 (GCF_000001405.40) for all inputs. The control was filtered against the human reference only | both experiments |

The single index and the six parts together hold the same 11,412,945 marker names (same SHA-256 of the two sorted lists, `ec8203f045074571655f0e402d40bf18c355555849154d4d3f9782fc54422f0c`).

Not used in the benchmark: the quick Kraken 2 index (PlusPF-8), the sheep and grapevine references, a host reference added by the user, the `vJan26` MetaPhlAn database.

## 5. Public data

All inputs are public sequencing runs, taken as FASTQ files from the European Nucleotide Archive (ENA).

| Run | Sample | BioProject | Read pairs deposited | Read pairs after filtering | Experiment A (Colab) | Experiment B (laptop) |
|---|---|---|---|---|---|---|
| SRR4875279 | Spontaneously fermented salami, day 7 (S_7_A) | PRJNA352236 | 3,240,847 | 984,860 | 3 paired comparisons (technical repeats) | yes |
| SRR4875292 | Spontaneously fermented salami, day 40 (S_40_B) | PRJNA352236 | 12,002,733 | 2,072,074 | 1 paired comparison | yes |
| ERR4757815 | Milk kefir (FS12) | PRJEB35321 | 4,232,345 | 3,574,488 | 1 paired comparison | yes |
| ERR4757841 | Kefir from pasteurized milk (FS43) | PRJEB35321 | 2,632,345 | 2,123,247 | 1 paired comparison | no |
| ERR2984773 | ZymoBIOMICS D6300 control, lot ZRC190633 | PRJEB29504 | 8,785,731 | 7,919,116 | 1 paired comparison | no |

Source studies: salami, Ferrocino et al. 2018, doi:10.1128/AEM.02120-17; kefir, Leech et al. 2020, doi:10.1128/mSystems.00522-20; control reads, Nicholls et al. 2019, doi:10.1093/gigascience/giz043.

## 6. Experiment A: paired comparison on Google Colab

**Machine.** Google Colab Enterprise, `n2-highmem-32` instance: 32 virtual CPUs, 256 GiB of nominal memory, 400 GiB SSD data disk. Each run had 4 logical CPUs. The Kraken 2 database was kept in memory.

**Design.** Seven paired comparisons, 14 runs. In each pair the conventional command-line workflow and ProfileMetaNanni used the same read files in the same session. In all seven pairs the filtered reads of the two workflows had the same SHA-256.

**MetaPhlAn.** In each pair the two workflows reported the same species.

| Input | Species in both workflows | Largest species difference (percentage points) |
|---|---|---|
| Salami, day 7 (3 pairs) | 27 | 0.001063 |
| Salami, day 40 | 30 | 0.001351 |
| Kefir FS12 | 6 | 0.000661 |
| Kefir FS43 | 6 | 0.001892 |
| D6300 control | 9 | 0.000350 |

The memory of the MetaPhlAn step (sampled maximum of the proportional set size, PSS, of the processes) was 34.62 to 34.82 GiB with the single index and 4.44 to 4.45 GiB with the six parts. In the control, about 5 % of the read-to-marker assignments differed between the two workflows (781,684 shared, out of 822,464 and 822,954). This was measured on the control only.

**Kraken 2 with Bracken.** In all seven pairs the Kraken 2 reports and the Bracken profiles were byte-identical. The sampled PSS maximum of this step was 103.85 to 108.87 GiB in both workflows, because the database was kept in memory.

## 7. Experiment B: feasibility trials on the laptop

**Machine and limits.**

| What | Value |
|---|---|
| Computer | laptop with Windows 11, Intel Core Ultra 9 275HX, 32 GiB of physical RAM, NVMe SSD |
| Linux | WSL2 |
| Memory limit | 8 GiB (8,589,934,592 bytes) on the Linux process group, set with `systemd-run` (`MemoryMax`) |
| Swap | disabled (`MemorySwapMax=0`) |
| Processors | 4 logical CPUs |
| Threads | Bowtie 2: 4. Kraken 2: 16 (the program multiplies the requested threads by four when the main table of the database is larger than the memory that Linux reports) |
| Kraken 2 database | read from the disk through memory mapping, with the disk-access library of the program (`motore/pmn_casuale.c`) active |

**Results.** ProfileMetaNanni completed the three runs: exit code zero, two readable profiles, no out-of-memory event, no swap use.

| Run | Sample | Time until both profiles | Peak memory of the Linux process group | Sampled PSS maximum |
|---|---|---|---|---|
| F2_W01_B_T02 | Salami, day 7 (SRR4875279) | 16 min 08 s | 7.23 GiB | 6.70 GiB |
| F2_W02_B_T01 | Salami, day 40 (SRR4875292) | 31 min 47 s | 7.24 GiB | 6.71 GiB |
| F2_W03_B_T01 | Kefir FS12 (ERR4757815) | 21 min 33 s | 7.22 GiB | 6.69 GiB |

The peak of the process group includes the file cache charged to the group. The time starts with read trimming and ends when the last output table is closed. It does not include installation or the download of reads and databases.

**MetaPhlAn.** The memory charged to the group during this step reached 7.04 to 7.15 GiB (sampled maximum). Each profile was compared with the ProfileMetaNanni profile of the same sample from experiment A: all numerical rows were identical (92 of 92, 92 of 92 and 29 of 29). The file hashes differ.

**Kraken 2 with Bracken.** The memory charged to the group during this step reached 7.21 to 7.23 GiB (sampled maximum). The Kraken 2 reports and the Bracken profiles were byte-identical to those of the same sample from experiment A.

**What this experiment does not show.**

- The laptop had 32 GiB of physical RAM. The limit applies to the Linux process group. This is not a test of a PC with 8 GB of physical RAM.
- The conventional workflow was not run within the limit. There is one diagnostic record of conventional Kraken 2 alone, with a 6 GiB limit: it was stopped before Kraken 2 wrote a report, with zero out-of-memory events. It is not a comparison on the same laptop at 8 GiB.
- Kefir FS43 and the control were analysed on Colab only.
- The disk was an NVMe SSD. Other kinds of disk were not tested.

## 8. Disk space

Disk space is a separate requirement from memory.

| What | Value | Source |
|---|---|---|
| Main table of the Kraken 2 database (`hash.k2d`) | 117,958,174,752 bytes, about 110 GiB | file size recorded before the laptop runs |
| Databases to download | 139.0 GB | sum of [`installer/catalogo.tsv`](../installer/catalogo.tsv) |
| Databases once extracted | 169.3 GB | sum of [`installer/catalogo.tsv`](../installer/catalogo.tsv) |
| Free space the installer asks for | about 180 GB | [README](../README.md#requirements) |

## 9. Earlier tests with 8 GB assigned (separate evidence)

These tests were made before the benchmark, with earlier builds of version 1.3.0. Those builds used MetaPhlAn 4.2.4 and removed host reads in one pass. They are not the configuration of the benchmark and are reported apart.

| Test | Configuration | Build | Parts of the program covered | Outcome |
|---|---|---|---|---|
| Ubuntu in a virtual machine, 10 November 2026 | Ubuntu 24.04 in WSL2, on the same laptop (32 GiB of physical RAM). The whole WSL2 virtual machine was limited to 4 processors and 8 GB of memory with 2 GB of swap; then 6 GB with no swap; then 4 GB with 1 GB of swap | commits `3d0aad5` and `3122362` | Ubuntu installer from scratch, engine, app. All the steps of the analysis, with the full Kraken 2 database | Whole salami sample SRR4875279 completed in the three settings (24 min, 26 min, 29 min 30 s with the download of the reads). The 13 output files were byte-identical to those of version 1.2. Control ERR2984773 completed with 8 GB and 2 GB of swap (2 h 34 min) |
| Windows in a virtual machine, 10 and 11 November 2026 | clean Windows 11 virtual machine on the same laptop, 8,192 MB of fixed memory, 4 processors, nested virtualisation. Linux inside WSL received 4,010,548 kB of memory and 1 GB of swap | zip from commit `a8143cb` | Windows installer with the real download, final test, app. All the steps of the analysis, with the full Kraken 2 database | Installation GREEN in 3 h 28 min. Whole salami sample SRR4875279 from the app in 59 min 8 s. 13 output files byte-identical to the reference. No process closed by the kernel. Swap used up to 75 % |
| Physical laptop with Ubuntu, 12 November 2026 | Ubuntu 26.04, Intel Core i7-1165G7, 15.3 GB of memory, 0.5 GB of swap, NVMe disk | version 1.3.0, earlier build | Ubuntu installer with the real download, final test, app, analysis of the example sample (200,000 pairs) | Installation completed. Example analysis from the app in 3 min 50 s, memory used up to 5.6 GB |

In these tests the virtual machine had 8 GB assigned, but the computer under it had 32 GiB of physical RAM. They are not tests of a PC with 8 GB of physical RAM.

## 10. Where the tables come from

The numbers on this page come from the supplementary material of the Technical Note.

| Content | Supplementary table |
|---|---|
| Inputs, public accessions, checksums of the read files | S5 |
| The 17 completed runs, with settings, times and memory | S6a |
| Three records left out of the benchmark (two attempts stopped before timing, one diagnostic run) | S6b |
| Memory by run and by step | S6c, also as `Stage_Memory.tsv` |
| Agreement by profiler, 30 comparisons | S7 |
| Control composition and marker assignments | S8 |
| Checks of the multi-sample module | S9 |
| Row-by-row native results | S10 |

The supplementary tables, the launch scripts and the execution logs of the benchmark are not in this repository. The tables are part of the supplementary material of the Technical Note. The author keeps the launch scripts and the complete logs.

## 11. What would need a new benchmark

- ProfileMetaNanni on a PC with 8 GB of physical RAM, with Windows 11 and with Ubuntu.
- The conventional workflow within an 8 GiB limit on the same laptop.
- Kefir FS43 and the control within the 8 GiB limit.
- A disk that is not an NVMe SSD.
- Installation and analysis from the app with the build of the benchmark, within the same limit.
- Other sample types and other host references.
