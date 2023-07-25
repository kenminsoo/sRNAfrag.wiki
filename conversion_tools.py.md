# Purpose

Convert between format types.

## conversion_tools.py - convert files

### `gff3_to_gtf`

Converts a GFF3 file to a GTF file.

### Parameters:
- `gff3_file` (str): Path to the input GFF3 file.
- `output_name` (str): Path to the output GTF file.

### Usage:
```
python conversion_tools.py gff3_to_gtf gff3_file output_name
```

---

### `tsv_to_gtf`

Converts a TSV file to a GTF file.

### Parameters:
- `tsv` (str): Path to the input TSV file.
- `out_name` (str): Path to the output GTF file.
- `extract_dictionary` (dict): Dictionary specifying additional information to include in the primary table. The keys are the column names, and the values are lists in the format `[gen_or_attribute, column_index_or_name]`, where `gen_or_attribute` is either 0 (for general data) or 1 (for attribute data), and `column_index_or_name` is the index or name of the column. i.e. `{"biotype":[1, "biotype"], "source":[1, "databases"]}`
- `fill_dict` (bool): Whether to fill the extraction dictionary automatically based on the TSV file header. (default: `True`)
- `skip_lines` (int): Number of lines to skip at the beginning of the TSV file. (default: `1`)
- `header` (bool): Whether the TSV file has a header row. (default: `True`)
- `csv` (bool): Whether the TSV file is in CSV format. (default: `False`)

NOTE! If you'd like to use tsv to gtf, it is an interactive script. Thus, please open python, and use this function in a python script. It will allow you to fill information in the command line. 

**Usage:**
```python
tsv_to_gtf(tsv, out_name, extract_dictionary=extract_dictionary, fill_dict=True, skip_lines=1, header=True, csv=False)
```

---

### `zero_to_one`

Converts a file with zero-based indices to one-based indices.

### Parameters:
- `gtf_file` (str): Path to the input file with zero-based indices.
- `out_name` (str): Path to the output file with one-based indices.

### Usage:
```
python conversion_tools.py zero_to_one gtf_file out_name
```

---

### `one_to_zero`

Converts a file with one-based indices to zero-based indices.

### Parameters:
- `gtf_file` (str): Path to the input file with one-based indices.
- `out_name` (str): Path to the output file with zero-based indices.

### Usage:
```
python conversion_tools.py one_to_zero gtf_file out_name
```

---

### `gtf_to_bed`

Converts a GTF file to BED format.

### Parameters:
- `gtf` (str): Path to the input GTF file.
- `outputname` (str): Path to the output BED file.
- `attribute_to_name` (str): Attribute name to be used as the BED name column. (default: `False`)

### Usage:
```
python conversion_tools.py gtf_to_bed gtf outputname attribute_to_name=False
```

---

### `bed_to_gtf`

Converts a BED file to GTF format.

### Parameters:
- `bed` (str): Path to the input BED file.
- `output` (str): Path to the output GTF file.
- `source` (str): Database source to be used in the GTF file.
- `biotype` (str): Biotype to be used in the GTF file.

### Usage:
```
python conversion_tools.py bed_to_gtf bed output source biotype
```

---

### `gtf_to_fasta`

Converts a GTF file to FASTA format.

### Parameters:
- `gtf` (str): Path to the input GTF file.
- `output` (str): Path to the output FASTA file.
- `ref_genome` (str): Reference genome file.
- `primary_key` (str): A primary key in the attributes column of the GTF file to set as the read name in the fasta file.

### Usage:
```
python conversion_tools.py gtf_to_fasta gtf output ref_genome primary_key
```
---

### `fasta_to_tsv`

Converts a fasta file to a two column tsv file with read name and sequence. 

### Parameters:
- `fasta` (str): Path to input fasta file.
- `output` (str): Path to output generated tsv file.
- `header_name` (str): Name of the non-sequence column.

### Usage:
```
python conversion_tools.py fasta_to_tsv fasta output header_name
```

### `tsv_to_fasta`
,,,, , ):

Converts a fasta file to a two column tsv file with read name and sequence. 

### Parameters:
- `tsv` (str): Path to input tsv file.
- `output` (str): Path to output generated fasta file.
- `key_col` (str): The column in tsv file to set as fasta read name.
- `seq_col` (str): The column in tsv file that has sequence information.
- `delim = "\t"` (str): delim.
- `skip = 1` (int): number of lines to skip (default is just the header)


### Usage:
```
python conversion_tools.py fasta_to_tsv fasta output header_name
```