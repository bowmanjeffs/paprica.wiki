The paprica directory structure and a brief description of the contents are as follows, directories are underlined and scripts are in bold.  Files and directories in italics will only be present if you build the database from scratch.
* **models**
    * **bacteria_ssu.cm**: This is the covariance model for the domain Bacteria from the Rfam database [here](http://rfam.xfam.org/family/SSU_rRNA_bacteria#tabview=tab9).
    * **archaea_ssu.cm**: Same as above, but for the domain Archaea.
    * **eukarya_ssu.cm**: Same as above, but for the domain Eukarya. 
    * _kmer_top_1e5.txt (build): This is a list of the top 100,000 amino acid 5mers account for variability between proteomes (as determined by PCA).  It is used to calculate the phi value (a measure of genomic plasticity) for each genome._
* **ref_genome_database**
    * archaea/bacteria/eukarya directories
        * **refseq**:  This directory contains subdirectories for each genome downloaded from Genbank.
        * **combined_[16S or 18S].[domain].tax.refpkg**: This is a reference package for phylogenetic placement.  Refer to the pplacer documentation for more details.
        * **genome_data.final.csv**: This file holds data for each completed genome downloaded from Genbank.  In addition to data provided by Genbank, it includes such things as clade number, a reasonable taxonomic description, genome size, number of 16S rRNA gene copies, etc.
        * **internal_probs.csv**: This is a matrix of all pathways contained in the current database and, for each internal node, the proportion of terminal daughter nodes the pathway appears in.
        * **internal_data.csv**: This file holds data for each internal node on the reference tree.  Each value is typically the mean of the values for all the terminal daughter nodes for the clade
        * **internal_ec_probs.csv**: This is a matrix of all EC numbered enzymes contained in the current database and, for each internal node, the proportion of terminal daughter nodes the enzyme appears in.
        * **internal_ec_n.csv**:  This is a matrix of the mean number of occurrences of all EC numbered enzymes in the terminal daughter genomes for each internal node.
        * **terminal_paths.csv**: This is a matrix of all pathways contained in the current database and their occurrence in each completed genome.
        * **terminal_ec.csv**: This is a matrix of the number of times each enzyme with an EC number appears in each genome.
        * **combined_[16S or 18S].tax.[domain].database_info.txt**: This file contains some information about the database, including when the database was built and the number of genomes it contains.  The primary reason for including this file was to provide some means of versioning different builds of the database.  The date of the database build will appear in the sample_data.txt file that paprica produces with each run.
    * **user**: This directory contains information that you would like to use to supplement the database completed from draft genomes.  It is only relevant if you plan to build the database from scratch using paprica-build.sh.
        * **user_ec.csv**: Genome annotations are always, at best, imperfect.  If you know that a genome should have an enzyme with an EC number, but that gene product isn’t represented in the genome’s Genbank file, you can add it here.  Enzymes added here will propagate to internal nodes on the reference tree but will not be used in pathway prediction (sorry).
        * **bacteria**: If you are building the database from scratch, and you have custom bacterial genomes paprica will look for them here.
        * **archaea**: If you are building the database from scratch, and have custom archaeal genomes paprica will look for them here.
    * **paprica-mgt.database**: This directory will only be present if you’ve run the paprica-build_mgt.py script, or downloaded (and untarred) the pre-built paprica-mgt.database here.  It contains the BWA and DIAMOND Blastx databases, and some custom files for metatranscriptomic or metagenomic analysis.
* **utilities**: This directory contains a variety of useful scripts, see the utilities Wiki page.
* **test.bacteria.fasta**:  A small file of arbitrary reads from the domain Bacteria.
* **test.archaea.fasta**: A small file of arbitrary reads from the domain Archaea.
* **test.eukarya.fasta**: A small file of arbitrary reads from the domain Archaea.
* `paprica-build.sh`: The core script for building the database.
* `paprica-run.sh`: The core script for running an analysis.
* `paprica-make_ref.py`:  Executed by paprica-build.sh, this script downloads genomes from either Genbank or MMETSP, extracts 16S rRNA sequences, calculates other information on the genomes, and prepares everything for building a reference tree.
* `paprica-build_core_genomes.py`:  Executed by paprica-build.sh, this script uses a reference tree to determine what pathways and enzymes are likely to be shared downstream of each branch point (internal node) on the tree.
* `paprica-place_it.py`:  Executed by paprica-run.sh and paprica-build.sh, this script either builds a reference package for phylogenetic placement or uses an existing reference package to conduct a phylogenetic placement.
* `paprica-tally_pathways.py`:  Executed by paprica-run.sh, this script compares the output of a phylogenetic placement with the paprica database to determine what enzymes and pathways are likely to be associated with each placement.
* `paprica-mgt_build.py`:  This script uses the paprica database to build an annotation database for metagenomic or metatranscriptomic analysis.
* `paprica-mg_run.py`:  This script uses DIAMOND blastx to annotate a metagenome against the paprica database, then predicts pathways on the annotation (optional).
* `paprica-mt_run.py`:  This script uses BWA to annotate a metatranscriptome against the paprica database.
