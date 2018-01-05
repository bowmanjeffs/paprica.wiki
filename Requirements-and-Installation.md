Complete instructions for installing paprica on OSX can be found [here](http://www.polarmicrobes.org/installing-paprica-on-mac-osx/).  Linux users should have little difficulty following those instructions with some common-sense modifications.

Paprica requires a bash equipped, Linux-like operating environment.  It was developed on Ubuntu.  I do not regularly test it on OSX, but I hear that it works fine.  Paprica will also work in Windows 10 with the bash shell installed.  For all operating systems, a virtual box appliance running Ubuntu with paprica and all dependencies pre-installed is available [here](http://www.polarmicrobes.org/extras/paprica-demo.ova).  Last, paprica is also available as an Amazon Web Service machine instance.  If you are interested in using the paprica AWS machine instance follow the instructions [here](http://www.polarmicrobes.org/paprica-on-the-cloud/).

Most users will be want to install paprica and the `paprica-run.sh` dependencies on their local system or server.  The `paprica-run.sh` script relies on several open-source tools to function.  All of these tools are mainstream and useful on their own if you’re working with 16S rRNA gene data.  Required tools for `paprica-run.sh` that should be located in your path are:
* Python 2.7, including these modules: pandas, joblib, Biopython
* Infernal, (including the easel/miniapps subdirectory*) 
* pplacer, must be v1.1alpha19 or later!
* Seqmagik

In addition this software is recommended for viewing the trees produced by pplacer:
Archaeopteryx (optional but highly recommended, it will allow you to view the phyloxml “fat” trees produced by guppy in the `paprica-place_it.py` script.

If you want to build the database from scratch you need all of the dependencies for paprica-run.sh plus:
1.	RAxML (pplacer will assume the combiled binary is standard-RAxML/raxmlHPC-PTHREADS-AVX2)
2.	Pathway-Tools

Last, if you use the `paprica-mg.py` or `paprica-mt.py` extensions for metagenomic or metatranscriptomic analysis you will need:
1.	DIAMOND
2.	BWA

*Easel is included as part of the Infernal package.  You simply need to make sure that infernal/easel/miniapps is included in your path.  For OSX users easel might be in a slightly different location, refer to [this](http://www.polarmicrobes.org/installing-paprica-on-mac-osx/) tutorial.
