The Python scripts called by `paprica-build.sh` and `paprica-run.sh` all have flags that you may want to modify in those shell scripts.  In the vast majority of user cases you won't want or need to change these flags, with the exception of the -n and -splits flags in `paprica-build.py`, and the -cutoff flag in `paprica-tally_pathways.py`.

`paprica-make_ref.py`:
* -cpus: The number of cpus for RAxML to use.  I don’t recommend more than 8, see RAxML manual for details.
* -domain: Which domain are you building the database for?  Either “archaea” or “bacteria”.
* -download: Do you want to initiate a fresh download of the genomes in Genbank?  Either “T”, “F”, or “test”.
* -ref_dir: The name of the reference directory (ref_genome_database unless you are building you own and want a different name).

`paprica-build_core_genomes.py`:
* -domain: Which domain are you building for?  Either “archaea” or “bacteria”.
* -pgdb_dir: The location where pathway-tools stores PGDBs.
* -ref_dir: The name of the reference directory (probably ref_genome_database).
* -tree: The phyloxml format tree that specifies the clade numbers within the reference tree.

`paprica-place_it.py`: This script has several flags.  If only -ref is specified a new reference package will be built, taking the name passed with -ref and adding the extension .refpkg.  The ref_genome_database directory must have a .fasta file of 16S rRNA sequences that you want to use to build the reference package of the same name as -ref.  Specifying -query indicates that instead of building a reference package you want to place reads onto an existing reference package.  If you specify -query you must also specify -splits.  If you don’t want to split the query file simply specify -splits 1.  If you want to use a random subsample of reads, for example to normalize the number of reads analyzed across samples (you should do this if you are making a comparative analysis across samples), specify the number of reads you would like to use with -n.  The -n flag is not required.
* -cpus: The number of cpus for RAxML to use during tree building.  You only need to specify this if you are building a new reference package (i.e. in paprica-build.sh).  Note that Infernal will always use as many cores as necessary.  More is not always better with RAxML, please refer to the RAxML documentation.
* -domain: The domain (bacteria or archaea) you are analyzing.  This specifies the reference package that will be used.
* -n: Optional.  The number of reads that should be subsamples from the query fasta file.
* -query: The name of the query fasta file, without .fasta
* -ref: The name of the reference package, without .refpkg.
* -ref_dir: The name of the reference directory (probably ref_genome_database).
* -splits: Optional. The number of files you would like to split the query into so that phylogenetic placement can proceed in parallel.  Be aware that there is significant memory overhead in making splits.  Placing reads on the combined_16S.tax reference package requires about 8 Gb.  Two splits will require 16 Gb.
* -unique: T or F, default is F.  When set to true the number of unique reads are tracked at each edge, along with the abundance of each unique read.  It is strongly recommended that you run Deblur or another denoising routine if you plan to use -unique T.

`paprica-tally.py`:  This script has the flags -o and -i to specify an output file name and the input file.
* -cutoff: This specifies the fraction of genomes in a clade that need to contain a given pathway or enzyme for that pathway to be assigned to a read placed at the node ancestral to the clade.
* -domain: The domain (bacteria or archaea) you are analyzing.  This specifies the reference package that will be used.
* -i: The name of the input csv file produced by Guppy in paprica_place_it.py.  You should use the complete file name, including the extension.
* -o: The name that you would like to use as prefix for the output files.  For example “-o test” will produce the files test.edge_data.csv, test.pathways.csv, test.sum_pathways.csv, and test.sample_data.txt.
* -ref_dir: The name of the reference directory (probably ref_genome_database).
* -omit:  If you have edges that you wanted omitted from you analysis (e.g. cyanobacteria that might be chloroplasts) put as range here, for example “-omit 5:7” to omit edges 5, 6, and 7.
* -override:  If there are placements to the reference tree that you know to be incorrect, you can force paprica to use a user-defined edge instead.  You can specify as many edges as you want as such “-override 1|3,16|14”, which tells paprica to replace information for edge 1 with that for edge 3, and edge 16 with that for 14.  Note that it is necessary to place this flag in quotes.
* -unique:  The name of the unique.seqs.csv file created by paprica-place_it.py.  You should use the complete file names, including the extension.  Requires that you ran paprica-place_it.py with the -unique flag set to “T”.  By default paprica assumes that you did not do this, and will not tally unique reads.

`paprica-mgt_build.py`:  This script builds a database that can be used to annotate a metagenome or metatranscriptome.   It contains all the proteins from the Bacteria and Archaea used in paprica that have an EC number, plus those proteins from the NCBI Refseq Viral database.  In order to build the paprica-mgt database you need to have first built a paprica database using paprica-build.sh.  To get around this you can get the relevant files here as a tarball (if you download these files you do not need to build the paprica database).  You should download the tarball to ref_genome_database, and untar the directory with “tar –xzvf paprica-mtg.database.tgz”.
* -ref_dir: The name of the directory containing the paprica database.  Default is ref_genome_database.

`paprica-mg_run.py`:  This script uses DIAMOND blastx to annotate a metagenome against the paprica-mg database (all unique enzymes with an EC number).
* -i: Input fasta or fasta.gz.
* -o: Prefix for output files.
* -ref_dir: Name of the directory containing the paprica database.  The paprica-mgt.database directory should be in the specified directory.  Default is ref_genome_database.
* -pgdb_dir: The location where pathway-tools stores PGDBs.
* -pathways: T or F, whether pathways should be predicted.  Pathway prediction for a single deep metagenome can take a long time.  If pathways are not predicted EC numbers are returned instead.  I don’t really recommend setting this flag to “T”.

`paprica-mt_run.py`:  This script uses BWA to annotate a metatranscriptome against the paprica-mt database (genes coding all unique enzymes with an EC number).
* -i: Input fasta or fasta.gz.  If you have PE reads you would enter two files, like: paprica-mt_run.py -i file1.fasta.gz file2.fasta.gz...
* -o: Prefix for output files.
* -ref_dir: Name of the directory containing the paprica database.
* -pgdb_dir: The location where pathway-tools stores PGDBs.  Only necessary if pathways are predicted.
* -pathways: T or F, whether pathways should be predicted.  This can take a long time.
* -t: The number of threads for bwa to use.
