# Purpose

Generate new gtf files by combining, mutating, and more.

## gtf_generation.py - to create new annotation files from sequence

### `align_hisat_gtf`

This function aligns transcripts with HISAT2 and generates new annotations. It takes an input GTF file, aligns the transcripts using HISAT2 with a specified index, and creates a new GTF file with the aligned annotations.

### Parameters:
- `gtf_file` (str): The path to the input GTF file.
- `output_gtf` (str): The path to the output GTF file.
- `index_name` (str): The name of the HISAT2 index.

### Usage:
```
python gtf_generation.py align_hisat_gtf gtf_file output_gtf index_name
```

---

### `generate_from_fasta`

This function aligns transcripts from a FASTA file using HISAT2 and generates new annotations. It takes an input FASTA file, aligns the transcripts using HISAT2 with a specified index, and creates a new GTF file with the aligned annotations. Intermediate files are stored in the specified directory.

### Parameters:
- `fasta` (str): The path to the input FASTA file.
- `output_gtf` (str): The path to the output GTF file.
- `index_name` (str): The name of the HISAT2 index.
- `new_dir` (str): The name of the directory to store intermediate files.

### Usage:
```
python gtf_generation.py generate_from_fasta fasta output_gtf index_name new_dir
```

---

### `bin_gtf`

This function bins a GTF file into smaller regions. It divides each sequence in the input GTF file into equal-sized bins and creates new entries for each bin. The resulting binned GTF file is stored in the output file. The `n` parameter specifies the number of bins, and the `addition_term` is a term that is appended to the number slice due to it taking on the remainder of bases after the length is divided by `n`.

### Parameters:
- `gtf` (str): The path to the input GTF file.
- `output` (str): The path to the output GTF file.
- `n` (int): The number of bins to divide each sequence into.
- `addition_term` (str): The key in gtf file (i.e. transcript_id) to append slice numbers to in new gtf file. 

### Usage:
```
python gtf_generation.py bin_gtf gtf output n addition_term
```