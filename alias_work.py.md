# Purpose

I was motivated to make this script after finding out that there are many versions of the same genome that all use different names. I realized quite quickly the limitations of making it geared only towards humans. You will see functions more related to humans in the beginning portions of the script. And the latter functions being more geared towards ensure that GTF and fasta files match with each other due to the nature of how BedTools work. 

Usage: python alias_work.py function arguments

## Commands

### `ref_combine`

Combine reference genomes.

### Parameters:
- `fa1_name` (str): The file name of the first reference genome in FASTA format.
- `fa2_name` (str): The file name of the second reference genome in FASTA format.
- `out_name` (str): The desired output file name for the combined reference genome.
- `reference` (str): The file name of a reference containing chromosome aliases and information in tabular format.


### Usage:
```
python alias_work.py ref_combine fast1.fa fasta2.fa fasta3.fa alias.tsv
```

---

### `gtf_naming_stan`

Standardize GTF (Gene Transfer Format) chromosome names when different aliases are used.

### Parameters:
- `gtf_file` (str): The file name of the GTF file to be standardized.
- `reference` (str): The file name of a reference containing chromosome aliases and information in tabular format.
- `out_name` (str): The desired output file name for the standardized GTF file.

### Usage:
```
python alias_work.py gtf_naming_stan fasta1.fa alias.tsv fasta2.fa
```

---

### `ref_chr_select`

Filter a reference genome based on a list of desired chromosomes.

### Parameters:
- `ref_genome` (str): The file name of the reference genome to be filtered.
- `out_name` (str): The desired output file name for the filtered reference genome.
- `chr_list` (list, optional): List of chromosome names to be included in the filtered output. Defaults to `['chr1', 'chr10', 'chr11', ...]`.

### Usage:
```
python alias_work.py ref_chr_select fasta1.fa fasta2.fa --chr_list=[chr1, chr2, chr3] // select first three chromosomes
```

To obtain a list of chromosomes from a reference genome, see fasta_chr_extract. 

---

### `gtf_chr_select`

Filter a GTF file based on a list of desired chromosomes.

### Parameters:
- `gtf` (str): The file name of the GTF file to be filtered.
- `out_name` (str): The desired output file name for the filtered GTF file.
- `chr_list` (list, optional): List of chromosome names to be included in the filtered output. Defaults to `['chr1', 'chr10', 'chr11', ...]`.

### Usage:
```
python alias_work.py gtf_chr_select gtf1.gtf gtf2.gtf --chr_list=[chr1,chr2,chr3]
```

---

### `bam_chr_extract`

Extract chromosome names from a BAM file.

### Parameters:
- `bam` (str): The file name of the BAM file.
- `out` (str): The desired output file name to store the extracted chromosome names.

### Returns:
- `chroms` (list): A list of extracted chromosome names.

### Usage:
```
python alias_work.py bam_chr_extract bam1.bam out1.txt
```

Will print out to the console a list of chromosomes from the bam file. 

---

### `fasta_chr_extract`

### Parameters:
- `fasta` (str): The fasta file to extract chromsomes from

### Returns:
- `chrs` (list): A list of extracted chromosome names.

### Usage:
```
python alias_work.py fasta_chr_extract fasta1.fa
```