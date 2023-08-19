# Overview

Scripts can be accessed from the command line by entering the directory, scripts, using the following syntax.

```
python analyze_srnafrag.py <function> <args>
```

Functions that are available will continually be updated with different functions. Improvements will include optimization, increased functionality, and better visualizations. 

# Functions

## `generate_mirna_controls_hsa`

Generates miRNA controls using AASRA counting for human samples. The function first copies necessary files into the sample directory and checks if any samples are compressed (in gzip format). If they are, they are decompressed. Then, it applies AASRA for processing the reads, followed by featureCounts to generate the miRNA control data.

### Parameters:
- `sample_dir` (str): Directory path where the sample files are located.
- `outname` (str): Output file name for the miRNA control data.

### Output:
- miRNA control data is generated in the specified sample directory with the given output name.

### Usage:
In the command line, within the `scripts` directory, use the following syntax:
```
python analyze_srnafrag.py generate_mirna_controls_hsa "/path/to/sample_dir" "output_file_name"
```

Note: The referenced files (with `.bt2` and `.saf` extensions) must be present in the `pub_figs` directory, and the [AASRA](https://github.com/biogramming/AASRA) tool should be installed in the system for this function to work correctly.

## `tpm_norm`

Performs the Transcripts Per Million (TPM) normalization for small RNA fragments in next-generation sequencing data. It first reads all the required files, calculates fragment lengths, normalizes the counts by length, and scales them using miRNA control data. Finally, it saves the result in a CSV file.

### Parameters:
- `merged_sources_tables` (str): Path to the CSV file containing the merged source tables.
- `ref_table` (str): Path to the reference table CSV file.
- `filtered_corrected_counts` (str): Path to the CSV file containing filtered and corrected counts.
- `cluster_peak_relation` (str): Path to the CSV file containing the cluster peak relations.
- `merged_counts` (str): Path to the CSV file containing the merged counts.
- `mirna_control` (str): Path to the file containing the miRNA control data, tab-delimited.
- `outname` (str): Output file name with the ".csv" extension, where the final result will be saved.

### Output:
- A CSV file with normalized counts, scaled according to miRNA control data, saved with the given output name.

### Usage:
In the command line, within the `scripts` directory, use the following syntax:
```
python analyze_srnafrag.py tpm_norm "merged_sources_tables.csv" "ref_table.csv" "filtered_corrected_counts.csv" "cluster_peak_relation.csv" "merged_counts.csv" "mirna_control.txt" "output.csv"
```

Note that this function should be called from the command line, inside the script `analyze_srnafrag.py`, where all the necessary packages and functions are imported.

## `add_primary_source_to_ref`

Add the primary source information to the reference table. This function reads various CSV files related to merged sources, filtered counts, reference tables, and cluster peaks. It then processes this data to identify primary sources based on specific criteria and adds a new column to the merged sources table containing these primary sources.

### Parameters:
- `merged_sources_tables` (str): Path to the CSV file containing the merged sources table.
- `ref_table` (str): Path to the CSV file containing the reference table.
- `filtered_corrected_counts` (str): Path to the CSV file containing filtered and corrected counts of fragments.
- `cluster_peak_relation` (str): Path to the CSV file containing information about the relationship between clusters and peaks.
- `outname` (str): Output name for the saved CSV file, containing the merged sources table with the added primary sources column.

### Output:
- A CSV file saved with the specified output name, containing the original merged sources table with an additional "primary_sources" column. This new column lists the primary sources for each merged ID.

### Usage:
To use this function, navigate to the directory containing the scripts and execute the following command in the terminal:

```
python analyze_srnafrag.py add_primary_source_to_ref "/path/to/merged_sources.csv" "/path/to/ref_table.csv" "/path/to/filtered_corrected_counts.csv" "/path/to/cluster_peak_relation.csv" "output_file.csv"
```

Replace the paths with the appropriate values for your specific use case.

## `plot_merged_ids_distribution`

Plot the distribution of merged identifiers (IDs) across different sources, capturing the small RNA fragments relationship in next-generation sequencing data. The function reads various CSV files, extracts the required information, and generates a plot illustrating the fragments' distribution.

### Parameters:
- `merged_sources_tables` (str): Path to the CSV file containing the merged sources table.
- `merged_id` (str): The specific ID representing the merged entities to be plotted.
- `ref_table` (str): Path to the CSV file containing the reference table.
- `filtered_corrected_counts` (str): Path to the CSV file containing filtered and corrected counts of fragments.
- `cluster_peak_relation` (str): Path to the CSV file containing information about the relationship between clusters and peaks.
- `outname` (str): Output name for the saved plot image.

### Output:
- A scatter plot saved as an image file showing the distribution of merged identifiers across different sources. The plot includes details such as start and end positions of fragments within each source.

### Exceptions:
- Raises a `ValueError` if only one source is associated with the merged ID.

### Usage:
To use this function, navigate to the directory containing the scripts and execute the following command in the terminal:

```
python analyze_srnafrag.py plot_merged_ids_distribution "/path/to/merged_sources.csv" "merged_id_value" "/path/to/ref_table.csv" "/path/to/filtered_corrected_counts.csv" "/path/to/cluster_peak_relation.csv" "output_image.png"
```

Replace the paths and `"merged_id_value"` with the appropriate values for your specific use case.

## `merged_sources_table`

Detect the sources from which merged sequences originate and create a table that associates the merged sequences with their respective sources.

### Parameters:
- `ref_table` (str): Path to the reference table file in CSV format, which must include the "original_id" column.
- `filtered_corrected_counts` (str): Path to the filtered and corrected counts file in CSV format, which must include the "ID" column.
- `output_name` (str): Output file name, where the table associating merged sequences with sources will be saved. The resulting file is in CSV format with "merged_id" and "source_set" columns.

### Output:
- CSV file with two columns: "merged_id" and "source_set". The "merged_id" column lists the merged sequences, and the "source_set" column contains the corresponding set of sources, separated by semicolons.

### Example Usage:
Assuming the required Python script is located in the "scripts" directory, the function can be invoked using the following command-line syntax:
```
cd scripts
python analyze_srnafrag.py merged_sources_table "ref_table.csv" "filtered_corrected_counts.csv" "output_name.csv"
```

## `rna_fold`

Ensure that ViennaRNA is added to your path before running this command. This will table a merged_id (from the merged_counts.csv file) and will output all secondary structure locations where the fragment could have originated from. 

### Parameters:
- `merged_id` (str): path to merged id from the merged_counts.csv file.
- `gtf` (str): filtered gtf used with the pipeline (from your fragments of interest)
- `ref` (str): path to annotated_ref_table.csv file. 
- `filtered` (str): path to filtered_corrected_counts.csv. 
- `cluster_tab` (str): path to cluster_peak_relationship_table.csv
- `out_dir` (str): out directory to output secondary structures with source transcript location. 

### Output:
- RNAfold images of all fragment points of originations.

* The directory is specified because of the case where there are multiple sources. 

### Usage:
```
cd scripts
python analyze_srnafrag.py rna_fold merged_1 gtf_filtered.gtf annotated_ref_table.csv filtered_corrected_counts.csv cluster_peak_relationship.csv out/dir/location
```

## `compare_merged`

Compare merged counts datasets between multiple runs to detect if there are clusters that exist in compared datasets. Users can expect one to many relationships. Handling can be done by grouping by one merged ID, and combining the counts in R or Python.

### Parameters:
- `dictionary_of_counts` (dict): input as argument with format, '{"run_name": "full_path_to_merged_counts", ...}'
- `output` (str): output name, add suffix ".csv"

### Output:
- csv file that depicts merged clusters that share fragments between datasets
- heatmap showing overlapping fragments between runs

### Usage:
```
cd scripts
python analyze_srnafrag.py compare_merged '{"human1":"/home/usr/data/merged_counts.csv", "human2":"/home/usr/data/run2/merged_counts.csv"}' comp_1.csv
```


## `compare_merged_hamming`

Compare merged counts datasets between multiples runs within a certain hamming distance. Note that it is slow as it loops as opposed to using license plates & pandas, which is much faster and is utilized in `compare_merged`.

### Parameters:
- `dictionary_of_counts` (dict): input as argument with format, '{"run_name": "full_path_to_merged_counts", ...}'
- `output` (str): output name, add suffix ".csv"
- `hamming_max` (int): max hamming distance acceptable. 

### Output:
- csv file that depicts merged clusters that share fragments between datasets
- heatmap showing overlapping fragments between runs

### Usage:
```
cd scripts
python analyze_srnafrag.py compare_merged_hamming '{"human1":"/home/usr/data/merged_counts.csv", "human2":"/home/usr/data/run2/merged_counts.csv"}' comp_1.csv 3
```
