# FAQ

## 1. "I am getting a chromosome not found error when trying to add sequences or while running the pipeline"

To speed up the performance of BedTools sequence extraction, we assume that that there would be an equal number of sequences and entries in the GTF file. This vulnerability was at a cost of being over 1000X faster (First method took hours, but was safe. Current method takes minutes.) To fix:

a) Extract chromosomes from the fasta file. Will return a list in the console. 
```
python alias_work.py fasta_chr_extract <fasta_file>
```
b) Filter the gtf file for chromosomes that are only in the reference genome you are using. 
```
python alias_work.py gtf_chr_select <input_gtf> <output_name> --chr_list=[]
```

## 2. "Why did you call system commands from python, as opposed to using bash shell scripts?"

A lot of the bash code used in this pipeline are one liners. Thus, we did not believe it to be necessary. However, we are aware of some weaknesses that come with such a choice. 

## 3. "Can your pipeline deal with annotation files that have duplicated sequences?"

Yes. One of the preprocessing measures deduplicates sequences to output a new GTF file with only the first occurrence. This not only speeds up the generation of the lookup table, but ensure that the multi-mapping corrections works correctly as it doesn't double count (since the lookup table is not contaminated with the duplicated sequence, and thus does not count it). This is important to consider since we are aligning against a transcriptome. Also, SAMtools just simply won't work if there are duplicated sequences. 

## 4. "Can I use any of the scripts from the command line?"

We use the Fire python package to offer command line support for all python functions. https://google.github.io/python-fire/guide/. 
For more information, please check out the other parts of our wiki. 

## 5. "What defines an alias?"

In this context, an alias is a sequence that has two IDs associated with it. 

## 6. "Can you give us some idea about the assumptions that are made behind this pipeline? What are some shortcuts taken that might not be the best practice?"

a) Implementation

   i) Firstly, quality checking is done on the first million reads, instead of the whole file.

   ii) We take only the first 101 alignments in the out-of-space module.

b)