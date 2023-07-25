# Purpose

Modify gtf files to add information.

gtf_modifiers.py - modify existing gtf files 

### `add_sequence_gtf`

This function adds the sequence information from a reference genome to a GTF file. It uses the `add_sequence_fast` function to extract the sequences and appends them as a new attribute with the specified attribute name in the output file.

### Parameters
- `gtf_file` (str): The path to the input GTF file.
- `ref_genome` (str): The path to the reference genome file in FASTA format.
- `output_name` (str): The desired name and path of the output file.
- `attribute_name` (str, optional): The name of the attribute to be added for the extracted sequences. Default is "bed_sequence".

### Usage
```
python gtf_modifiers.py add_sequence_gtf gtf_file ref_genome output_name attribute_name
```

---

### `add_sequence_bed`

This function adds the sequence information from a reference genome to a BED file. It uses the `add_sequence_fast` function to extract the sequences and appends them as an **additional column** in the output file.

### Parameters
- `bed_file` (str): The path to the input BED file.
- `ref_genome` (str): The path to the reference genome file in FASTA format.
- `output_name` (str): The desired name and path of the output file.

### Usage
```
python gtf_modifiers.py bed_file ref_genome output_name
```

---

### `gtf_change_middle`

This function modifies the value of the "exon" attribute in a GTF file to a new specified value. It replaces the original value with the desired value.

### Parameters
 - `gtf_file` (str): The path of the input GTF file.
 - `out_name` (str): The desired output name for the file.
 - `change_value` (str): The value to replace the "exon" attribute column with. 

 ### Usage
 ```
python gtf_modifiers.py gtf_change_middle gtf_file out_name change_value
 ```

---

### `filter_gtf`

Filters a GTF file based on a specified feature and value.

### Parameters:
- `input_gtf` (str): Path to the input GTF file.
- `output_name` (str): Path to the output file.
- `filter_by` (str): The feature to filter by.
- `value` (str): The value to filter for.
- `skip` (bool, optional): If `True`, skips a specified number of lines. Default is `False`.
- `num` (int, optional): The number of lines to skip. Default is `1`.

### Usage:
```
python gtf_modifiers.py filter_gtf input_gtf output_name filter_by value skip=False num=1
```

---

### `select_column`

Selects rows from a GTF file where a specific column matches a given value.

### Parameters:
- `input_gtf` (str): Path to the input GTF file.
- `output_name` (str): Path to the output file.
- `col_number` (int): The index of the column to select.
- `value` (str): The value to match in the specified column.

### Usage:
```
python gtf_modifiers.py select_column input_gtf output_name col_number value
```

---

### `filter_column`

Filters out rows from a GTF file where a specific column matches a given value.

#### Parameters:
- `input_gtf` (str): Path to the input GTF file.
- `output_name` (str): Path to the output file.
- `col_number` (int): The index of the column to filter.
- `value` (str): The value to filter out in the specified column.

#### Usage:
```
python gtf_modifiers.py filter_column input_gtf output_name col_number value
```

---

### `merge_overlaps`

Merges overlapping transcripts in a GTF file.

#### Parameters:
- `gtf_file` (str): Path to the input GTF file.
- `output_tsv` (str): Path to the output TSV file.
- `output_gtf` (str): Path to the output GTF file.
- `offset` (int): Number of nucleotides to extend beyond a transcript to merge. (i.e. merge x and y if within `offset` n.t.)

#### Usage:
```
python gtf_modifiers.py merge_overlaps gtf_file output_tsv output_gtf offset
```

---

### `key_biotype_gtf`

Assigns biotypes to transcripts in a GTF file based on a dictionary mapping.

### Parameters:
- `gtf_file` (str): Path to the input GTF file.
- `gtf_output` (str): Path to the output GTF file.
- `a_dict` (dict): Dictionary mapping data origins to biotypes.

### Usage:
```
python gtf_modifiers.py key_biotype_gtf gtf_file gtf_output a_dict
```

---

### `standardize_attributes`

Standardizes attributes in a GTF file based on a dictionary mapping.

### Parameters:
- `gtf_file` (str): Path to the input GTF file.
- `gtf_output` (str): Path to the output GTF file.
- `a_dict` (dict): Dictionary mapping attribute identifiers to new attribute names.

### Usage:
```
python gtf_modifiers.py standardize_attributes gtf_file gtf_output a_dict
```
---

### `add_attribute_to_key`
This function is designed to add a new attribute from a source file to each entry in a GTF file, based on a key present in both the GTF and source file.

### Parameters:
- gtf_file (str): This is the path to the GTF file to which new attributes are to be added.

- attribute_source (str): The path to the source file from which the new attribute is to be taken.

- source_key_col (int): The index of the column in the source file that contains the key to be matched with the GTF file.

- source_attribute_col (int): The index of the column in the source file that contains the attribute to be added to the GTF file.

- gtf_key (str): The attribute name in the GTF file to be matched with the key from the source file.

- attribute_name (str): The name to be assigned to the new attribute in the GTF file.

- output (str): The path to the output file to which the updated GTF file is to be written.

- delim (str, optional): The delimiter used in the source file. Default is \t.

### Usage:
```
python gtf_modifiers.py add_attribute_to_key gtf_file attribute_source source_key_col source_attribute_col gtf_key attribute_name output delim
```

---

### `merge_two_attributes`

This function merges the values of two existing attributes in a GTF file into a new attribute, with the values separated by a specified delimiter.

### Parameters:
- gtf_file (str): This is the path to the GTF file in which the attributes are to be merged.

- attribute1 (str): The name of the first attribute to be merged.

- attribute2 (str): The name of the second attribute to be merged.

- new_name (str): The name to be assigned to the new, merged attribute.

- output (str): The path to the output file to which the updated GTF file is to be written.

- delim (str, optional): The delimiter used to separate the values of the merged attributes. Default is _

### Usage
```
python gtf_modifiers.py merge_two_attributes gtf_file attribute1 attribute2 new_name gtf_key output delim
```

---

### `gtf_anti_join`

This function performs an anti-join operation between two GTF files, i.e., it returns a GTF file that includes only the entries in the first GTF file (gtf1) that do not have a matching key in the second GTF file (gtf2).

### Parameters:
- gtf1 (str): The path to the first GTF file.

- gtf2 (str): The path to the second GTF file.

- matchkey (str): The attribute name in the GTF files that is used as the key for the join operation.

- output (str): The path to the output file to which the result of the anti-join operation is to be written.

### Usage:
```
python gtf_modifiers.py gtf_anti_join gtf1 gtf2 matchkey output
```