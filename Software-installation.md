
#### **RepeatMasker installation**

Renzo Balboa

RepeatMasker v4.1.2-p1 was installed following the instructions in <http://www.repeatmasker.org/RMDownload.html>.

RepeatMasker was set up to use rmblast version v2.11.0 by default to find repeat sequences. RMBlast was installed using instructions obtained from <http://www.repeatmasker.org/RMBlast.html> in /g/data/xl04/rb9779/software/RepeatMasker/4.1.2-p1/RepeatMasker/Libraries. Prebuilt libraries for Linux were used in the installation.

The latest version of Dfam (v3.4) was installed <https://www.dfam.org/releases/Dfam_3.4/families/Dfam.h5.gz>.  This was done as RepeatMasker contains a limited set of annotations from Dfam out of the box. Dfam.h5.gz was downloaded and gunzipped in the RepeatMasker/Libraries directory before configuration.

Tandem Repeat Finder v4.0.9.1 was downloaded and installed in /g/data/xl04/rb9779/software/TRF/4.09.1. 

RepBase RepeatMasker edition was installed as part of the process (final version 10/26/2018). This contained the following, which was installed into the RepeatMasker/Libraries Directory.
Libraries/
Libraries/RMRBSeqs.embl
Libraries/README.RMRBSeqs

RepBase 26.07 was downloaded (subscription only) into /g/data/xl04/rb9779/software/RepeatMasker/libraries for use in later steps.

RepeatMasker was then configured using the above paths.

A 'RepeatMasker' module was installed at /g/data/xl04/rb9779/modules/RepeatMasker/4.1.2-p1, which links to perllib and python3 (h5py library) prerequisites in the /g/data/xl04/rb9779/modules directory.

RepeatMasker was then tested on a test dataset /g/data/xl04/rb9779/repeatmasker/test, giving the same results as <https://davetang.org/wiki2/index.php?title=RepeatMasker>.

__________
Notes:

Installation output:
The program is installed with a the following repeat libraries:
File: /g/data/xl04/rb9779/software/RepeatMasker/4.1.2-p1/RepeatMasker/Libraries/RepeatMaskerLib.h5
Database: Dfam withRBRM
Version: 3.4
Date: 2021-07-21

Dfam - A database of transposable element (TE) sequence alignments and HMMs.
RBRM - RepBase RepeatMasker Edition - version 20181026

Total consensus sequences: 326778
Total HMMs: 281913


Further documentation on the program may be found here:
  /g/data/xl04/rb9779/software/RepeatMasker/4.1.2-p1/RepeatMasker/repeatmasker.help
