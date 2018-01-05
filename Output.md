Running `paprica-run.sh` will produce a number of output files.  Many will be useful in a downstream analysis.  Running a file named test.fasta would produce:
* **test.[domain].combined_16S.[domain].tax.fasta**: The query file combined with the reference alignment, as required by pplacer.
* **test.[domain].combined_16S.[domain].tax.clean.fasta**: The combined file with the names cleaned of punctuation that might break pplacer.
* **test.[domain].combined_16S.[domain].tax.clean.align.sto**: A Pfam format alignment returned by Infernal. 
* **test.[domain].combined_16S.[domain].tax.clean.align.fasta**: Conversion from Pfam format to fasta.
* **test.[domain].combined_16S.[domain].tax.clean.align.jplace**: Output from the pplacer phylogenetic placement.
* **test.[domain].combined_16S.[domain].tax.clean.align.csv**: Output from the pplacer phylogenetic placement, in a human readable format.
* **test.[domain].combined_16S.[domain].tax.clean.align.phyloxml**: A “fat” style tree of the phylogenetic placements.
* **test.[domain].edge_data.csv**: Real or predicted genome data for terminal and internal nodes respectively:
    * **edge_num**: the edge number assigned during database construction.
    * **nedge**: the number of placements made to that edge (i.e. edge abundance in your sample).
    * **post_prob**: mean posterior probabilities for placements to that edge, see pplacer documentation for details.
    * **map_ratio**: mean percent identity to edge for all placements at that edge.
    * **map_overlap**: mean shared bases with edge for all placements at that edge.
    * **taxon**: a reasonable taxonomic name from the NCBI taxonomy.
    * **n16S**: the 16S rRNA gene copy number.
    * **nedge_corrected**: the copy number corrected edge abundance.
    * **nge**: the number of genetic elements (chromosomes + plasmids).
    * **ncds**: the number of coding sequences.
    * **genome_size**: total size of the genome in bp.
    * **phi**: a measure of genomic plasticity, 1 is maximum (infinitely high genomic plasticity), 0 is minimum.
    * **clade size**: how many terminal daughter nodes the clade has.  1 indicates a terminal node.
    * **npaths_terminal**: the mean number of pathways found in terminal daughters (internal nodes only).
    * **nec_terminal**: the mean number of enzymes with EC numbers found in terminal daughters (internal nodes only).
    * **branch_length**: the branch length to the node in the reference tree.
    * **GC**: the GC content of the genome
    * **npaths_actual**: the number of pathways inferred for internal nodes (falling above the cutoff set in paprica_tally_pathways) or predicted for terminal nodes.
    * **nec_actual**: the number of enzymes with EC numbers inferred for internal nodes (i.e. falling above the cutoff set in paprica_tally_pathways) or present in the annotation for terminal nodes.
    * **confidence**: the confidence score calculated for that edge
* **test.[domain].pathways.csv**: A matrix of the pathways predicted or inferred according to edge.  Abundance is normalized to 16S rRNA gene copy number.
* **test.[domain].sum_pathways.csv**: A two column matrix, column 1 is pathways and column2 is abundance in the sample.  All possible pathways for that version of the database are reported, and pathways are in lexicographic order, to make it easy to combine multiple samples into a single matrix, which is probably what you want to do.
* **test.[domain].sum_ec.csv**: A two column matrix, column 1 is pathways and column2 is abundance in the sample.  All possible pathways for that version of the database are reported, and pathways are in lexicographic order, to make it easy to combine multiple samples into a single matrix, which is probably what you want to do.
* **test.[domain].ec.csv**: The number of enzymes with EC numbers reported or predicted for each edge.  Abundance is normalized to 16S rRNA gene copy number.
* **test.[domain].sample_data.txt**: Some useful data for the sample, in a tab-delimited format.
    * **npathways**: total unique pathways in the sample “pathway richness”
    * **ppathways**: the total number of pathways found in the current database
    * **nreads**: the total number of reads analyzed
    * **sample_confidence**: the weighted mean confidence score
    * **database_created_at**: when the database used for sample analysis was created
* **test.[domain].unique.seqs.csv**: An abundance table of the unique sequences.  This is an intermediate file, use **test.[domain].unique_seqs.csv** for your analysis.  This file is only present if you use the -unique T flags.
    * **Index column**: a hash of the sequence
    * **abundance**: the number of times the sequence appeared in the sample
    * **edge_num**: the edge number the sequence was assigned
    * **rep**: The sequence name for a representative sequence, should you want to take a closer look.
* **test.[domain].unique_seqs.csv**: A more sophisticated abundance table of the unique sequences.  This file is only present if you use the -unique T flags.
    * **identifier**: the hash of the sequence concatenated with the edge number
    * **abundance**: the number of times the sequence appeared in the sample
    * **edge_num**: the edge number to which the sequence was assigned
    * **rep**: the name of a representative sequence
    * **abundance_corrected**: sequence abundance divided by the number of 16S rRNA gene copies for that edge
    * **taxon**: edge taxon name

Running the `paprica-mg_run.py` script will produce the following output for the specified output file prefix of “test”, with the -pathways flag set to T:
* **test.annotation.csv**: The number of hits in the metagenome, by EC number.  This is probably the most useful file to you.  The columns are:
    * **index**: The accession of a representative protein from the database
    * **genome**: Genome the representative protein comes from
    * **domain**: Domain of this genome
    * **EC_number**:  The EC number
    * **product**: A sensible name for the gene product
    * **start**: Start position of the gene in the genome
    * **end**: End position of the gene in the genome
    * **n_occurences**: The number of occurrences of this EC number in the database
    * **nr_hits**: The number of reads that matched this EC number.  Each read is allowed only one hit.
    * **n_cds**: The number of occurrences of this gene sequence in the dataset
    * **n_trans**: The number of occurrences of this gene product in the dataset
* **test.paprica-mg.nr.daa**: The DIAMOND format results file.  Only one hit per read is reported.
* **test.paprica-mg.nr.txt**: A text file of the DIAMOND results.  Only one hit per read is reported.
* **test_mg.pathologic** (for -pathways T only): A directory containing .gbk files for each genome in the paprica database that received a hit, with each EC number that got a hit for that genome.
* **test.pathways.txt**: A simple list of all the pathways that were predicted for the metagenome.
* **test.paprica-mg.txt** (for -pathways T only): A text file of the DIAMOND results, as many hits were reported as there are genomes in the database.  You probably want to get rid of this right away to save space.
* **test.paprica-mg.daa** (for -pathways T only): A DIAMOND format results file, as many hits were reported as there are genomes in the database.  You probably want to get rid of this right away to save space.
* **testcyc** (for -pathways T only): A directory in ptools-local with the PGDB and reports for the pathway prediction.

`Running the paprica-mt_run.py` script will produce the following output for the specified output file prefix of “test”:
* **test.sam.gz**: Mapping results, in SAM format.
* **test.tally.ec.csv**: CSV format file of each mapped gene.  Columns are:
    * **protein id**
    * **genome**
    * **domain**
    * **EC_number**
    * **product name**
    * **number of reads mapped**
* **test.paprica-mt_report.txt**: Some helpful stats including the query file name, number of reads, number of hits, number of genomes with a hit.
