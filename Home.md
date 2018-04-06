# Overview

**VNTRseek** is a computational pipeline for the detection of VNTRs. Given an input reference set of TRs and a set of next-generation sequencing reads, such as those produced by Illumina, VNTRseek produces a database and a VCF file with VNTR calls.

Currently, input reads in FASTA and FASTQ format are supported. Files must be compressed either using plain gzip (.gz) or gzip then tar (.tar.gz). BAM support is planned.

VNTRseek is also capable of running on clusters, though only the Grid Engine queuing system has been tested. Support for other platforms as pull requests is welcome.

The current release is version 1.08. Version 1.09 is being developed and adds the following:

- TRF updated to 4.09
- Most compression formats are now accepted (.gz, .tar.gz/.tgz, .bz2, .tar.bz2/.tbz2, .xz, .tar.xz/.txz) for FASTA/FASTQ files
- FASTA/FASTQ files are read using [seqtk](https://github.com/lh3/seqtk)
- BAM file support (requires [samtools](http://www.htslib.org/download/))
- A script to determine indistinguishable TRs in your reference set

A subsequent version will include all the above and drop the dependency on MySQL in favor of SQLite, a lightweight, embedded database system.

### Important

- Only CentOS 6 and Ubuntu 12.10 and up have been tested.
- Only a Linux 64-bit version of our software is available at this time.
- Currently, the default install path is valid only on UNIX-like
platforms.