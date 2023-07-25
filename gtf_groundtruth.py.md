# Purpose

## 5) gtf_groundtruth.py - generate a ground truth dataset of different levels of mismatching of sequences

### `generate_groundtruth`

Generates a ground truth database that represents how different transcripts will map to each other with varying mismatch levels.

### Parameters:

- `gtf` (str): Path to the GTF file containing transcript information.
- `ref` (str): Path to the reference genome file.
- `new_dir` (str): Path to the directory where the output files will be saved.
- `primary_key` (str): The primary key column name for the primary table.
- `information_dict` (dict): Dictionary specifying additional information to include in the primary table. The keys are the column names, and the values are lists in the format `[gen_or_attribute, column_index_or_name]`, where `gen_or_attribute` is either 0 (for general data) or 1 (for attribute data), and `column_index_or_name` is the index or name of the column. i.e. `{"biotype":[1, "biotype"], "source":[1, "databases"]}`
- `hisat` (bool, optional): Whether to use HISAT2 for alignment. Defaults to False.
- `num_mismatch` (int, optional): The maximum number of mismatches allowed during alignment. Defaults to 2.  **Each increase will make this run much slower**
- `input_fasta` (str, optional): Path to the input FASTA file for alignment. Defaults to "sequences.fasta". Change to align with another fasta. Keys are what would be read names in the fasta. 
- `p` (int, optional): Number of cores to use.

### Usage:

```python
generate_groundtruth("transcripts.gtf", "reference_genome.fa", "output_dir", "transcript_id", {"gene_name": [1, "gene_name"], "gene_type":[0, "miRNA"]}, hisat=False, num_mismatch=3, input_fasta="input.fasta", p=2)
```

---

### `generate_fasta`

Generate a FASTA file from a primary_df with the following fields:
transcript_id
sequence
length

```python
generate_fasta(primary_df, new_dir)
```

- `primary_df` (str): DataFrame containing the primary table.
- `new_dir` (str): Path to the directory where output files should be saved.

---

### `create_primary_table`

This function creates a primary table from a GTF (Gene Transfer Format) file. The table includes sequence data, length, and other information specified in the `information_dict`. The output of this function is a pandas DataFrame.

#### Parameters:
- `gtf` (str): The input GTF file.
- `ref` (str): Reference sequence file (FASTA format).
- `primary_key` (str): Primary key used to uniquely identify records in the DataFrame.
- `information_dict` (dict): Additional information to include in the DataFrame.
- `new_dir` (str): Directory to save the output DataFrame.

### `generate_index_hisat`, `generate_index_bowtie2`, `generate_index_bowtie`

These functions generate an index for the sequences using either HISAT2 or Bowtie2. These tools are used for aligning sequencing reads.

#### Parameters for `generate_index_hisat` and `generate_index_bowtie2`:
- `new_dir` (str): Directory containing sequence files for which to generate an index.

#### Parameters for `generate_index_bowtie`:
- `fasta` (str): Path to the input FASTA file.
- `outname` (str): Name of the output index file.

### `index_exist`

This function checks if an index exists in the specified directory.

#### Parameters:
- `new_dir` (str): Directory in which to check for an index.

### `hisat_align`, `bowtie_align`, `bowtie_align_pipeline`

These functions perform sequence alignment using either HISAT2 or Bowtie2.

#### Parameters:
- `new_dir` (str): Directory containing sequence files to align.
- `num_mismatch` (int, optional): Maximum number of mismatches allowed. Defaults to 2.
- `input_fasta` (str, optional): Path to the input FASTA file. Defaults to "sequences.fasta".
- `p` (int, optional): Number of threads to use in the alignment process. Defaults to 1.
- `index` (str, optional for `bowtie_align`): Name of the index file.
- `index_name` and `working_dir` (str, specific to `bowtie_align_pipeline`): Name of the index file and the working directory for the alignment process.

### `parse_sam`

This function parses a SAM (Sequence Alignment/Map) file to extract sequences with a specified number of mismatches.

#### Parameters:
- `new_dir` (str): Directory containing the SAM file.
- `num_mismatch` (int, optional): Maximum number of mismatches allowed. Defaults to 2.

### `create_table`

This function creates a table from the parsed SAM file.

#### Parameters:
- `new_dir` (str): Directory containing the parsed SAM file.
- `num_mismatch` (int, optional): Maximum number of mismatches allowed. Defaults to 2.

### `eliminate_duplicates`, `eliminate_duplicates_tsv`

These functions eliminate duplicate sequences from a DataFrame. If a duplicate sequence is found, an alias entry is created that maps to the original transcript id. The first function processes a DataFrame, while the second processes both a DataFrame and a TSV file.

#### Parameters:
- `df` (DataFrame): Input DataFrame.
- `information_dict` (dict, specific to `eliminate_duplicates`): Additional information to include in the DataFrame.
- `new_dir` (str): Directory to save the output DataFrame.
- `tsv` (str, specific to `eliminate_duplicates_tsv`): Path to the input TSV file.
- `tsv_source` and `df_source` (str, specific to `eliminate_duplicates_tsv`): Source identifier for TSV and DataFrame.

### `generate_fasta`

This function generates a FASTA file from the primary DataFrame. A FASTA file is a text-based format for representing either nucleotide sequences or peptide sequences.

#### Parameters:
- `primary_df` (DataFrame): Input DataFrame containing sequence information.
- `new_dir` (str): Directory to save the output FASTA file.