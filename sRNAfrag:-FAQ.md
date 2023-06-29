# FAQ

1. "I am getting a chromosome not found error when trying to add sequences or while running the pipeline"

To speed up the performance of BedTools sequence extraction, we assume that that there would be an equal number of sequences and entries in the GTF file. This vulnerability was at a cost of being over 1000X faster (First method took hours, but was safe. Current method takes minutes.) To fix:

a) Extract chromosomes from the fasta file. Will return a list in the console. 
```
python alias_work.py fasta_chr_extract <fasta_file>
```
b) Filter the gtf file for chromosomes that are only in the reference genome you are using. 
```
python alias_work.py gtf_chr_select <input_gtf> <output_name> --chr_list=[]
```

2. "Why did you call system commands from python, as opposed to using bash shell scripts?"

A lot of the bash code used in this pipeline are one liners. Thus, we did not believe it to be necessary. However, we are aware of some weaknesses that come with such a choice. 