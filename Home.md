# Welcome to the sRNAfrag wiki!
## Thank you for checking out our github repo!

All code is built by Ken Nakatsu, Emory University, '25. The wiki was generated with the assistance of ChatGPT. Please email me at knakats@emory.edu or minsookatsu@gmail.com if you find any issues.

sRNAfrag is a pipeline to analyze small RNA fragmentation from small RNA sequencing data. It is packaged with a set of tools to work with GTF files specifically in the context of small RNAs. 

## Overview

Current we have over 60 functions documented! They generate annotations (specifically, they label copy ids in the genome such that full genome alignment can be better utilized) compare databases, and so much more!

## Usage — sRNAfrag, sRNA fragmentation Pipeline
For installation please see the [main page.](https://github.com/kenminsoo/sRNAfrag). 
1. [FAQ](https://github.com/kenminsoo/sRNAfrag/wiki/sRNAfrag:-FAQ) - For some common problems I came across during development.
2. [Scripts](https://github.com/kenminsoo/sRNAfrag/wiki/sRNAfrag-Related-Scripts) - For the scripts that can be used to process sRNAfrag outputs.
3. [Reproduce Results](https://github.com/kenminsoo/sRNAfrag/wiki/Reproduce-Results) — Reproduce results from our paper.
4. [Minimal Tutorial](https://github.com/kenminsoo/sRNAfrag/wiki/Minimal-Tutorial) — An example of you can use use sRNAfrag.

## Usage - sRNAscripts, Scripts to work with GTF files
1. [alias_work.py](https://github.com/kenminsoo/sRNAfrag/wiki/alias_work.py) - To work with chromosomal **aliases**
2. [conversion_tools.py](https://github.com/kenminsoo/sRNAfrag/wiki/conversion_tools.py) - To **convert** files to and from GTF, fasta, and more.
3. [gtf_generation.py](https://github.com/kenminsoo/sRNAfrag/wiki/gtf_generation.py) - To **create** new annotation files from sequences and GTF files
4. [gtf_modifiers.py](https://github.com/kenminsoo/sRNAfrag/wiki/gtf_modifiers.py) - To **modify** existing gtf files, i.e. changing keys, adding parent-child relationships
5. [gtf_groundtruth.py](https://github.com/kenminsoo/sRNAfrag/wiki/gtf_groundtruth.py) - To generate a **ground truth** dataset of different levels of mismatching of sequences
6. [gtf_descriptors.py](https://github.com/kenminsoo/sRNAfrag/wiki/gtf_descriptors.py) - To **describe** annotation files, i.e. the number of times certain attributes appear
7. [Use Cases](https://github.com/kenminsoo/sRNAfrag/wiki/Tool-Use-Cases) - How these scripts can be used to parse annotations.

## Contact
Please feel free to contact me:

Ken Nakatsu

knakats@emory.edu

If you have any questions regarding the wiki, choices, or issues. Please include sRNAfrag in the title.

Feel free to request annotation file generation requests.

## Table Info
![sRNA_tables](https://github.com/kenminsoo/sRNAfrag/assets/109522307/7d8af672-4139-469c-9284-f59e0349a32c)

# Development Idea and TDL. Please Email me if you'd like to help (or if you'd like to bring this development into a cross lab group effort) :)
* Use Neo4J to manage and query graphs
* Do more extensive graph theory type analysis. I'll try to take a grad. level graph theory course in Fall '24, so we'll see if I can get a colab with a cool professor there.
* make a GUI?
* make it more intuitive to compare across datasets