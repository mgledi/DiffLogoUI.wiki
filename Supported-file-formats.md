### Alignments
Alignment files are allowed to contain several tab separated columns. The first column must contain the sequences representing the motif. These sequences must have equal lengths. The length of the first sequence is taken as the reference length and an error is reported when an other sequence has a different length. Empty lines are allowed. File extensions indicating alignment files are **.txt**, **.text**, **.alignment**, and **.al**. Example files can be found here: https://github.com/mgledi/DiffLogo/tree/master/inst/extdata/alignments.

### Fasta
See https://en.wikipedia.org/wiki/FASTA for a description of the popular FASTA format. DiffLogo.com handles FASTA files very similar to Alignments. The given sequences in the file must all be of the same length. The given sequences not be wrapped, i.e. each sequence is on exactly one line. The length of the first sequence is taken as the reference length. An error is reported when another sequence has a different length. File endings indicating an alignment file are **.fa** and **.fasta**. Example files can be found here: https://github.com/mgledi/DiffLogo/tree/master/inst/extdata/alignments.

### Homer
The Homer toolbox is designed for the analysis of next-generation sequencing data and the discovery of sequence motifs (http://homer.salk.edu/homer/).
The Homer toolbox introduces the Homer file format (http://homer.salk.edu/homer/ngs/formats.html).
The file extension indicating Homer files are **.motif** and **.homer**.  Examples can be found here: http://homer.salk.edu/homer/motif/HomerMotifDB/homerResults.html.

### Jaspar
The JASPAR database consists of smaller subsets of profiles known as collections. Each of these collections have different goals as described below. The main collection is known as JASPAR CORE and contains a curated, non-redundant set of TF binding profiles. All profiles are derived from published collections of experimentally defined transcription factor binding sites for multi-cellular eukaryotes. 
The user can download a file containing all binding sites of a TF or PFM like Jaspar file.
The Jaspar motif format is defined here (http://jaspar.genereg.net/html/TEMPLATES/help.html#start-page).
The file extension indicating Jaspar files are **.jaspar** and **.jas**. An example can be found here: http://jaspar.genereg.net/html/DOWNLOAD/JASPAR_CORE/pfm/individual/MA0466.1.pfm.

### PFM
A PFM (Position Frequency Matrix) file consists _A_ lines and _M_ tab separated columns, where _A_ denotes the number of symbols of the alphabet and _M_ denotes the length of the motif. The _A_ lines are sorted lexicographically according to the one-letter-code of the bases or amino acids. Allowed alphabet sizes are 4 and 20, where an alphabet size of 4 implies the DNA alphabet and an alphabet size of 20 implies the amino acids alphabet. The RNA alphabet is currently not supported for this file format. Each value must be an integer value. An error is reported when a number can not be parsed or a value is not an integer value. The file extension indicating PFM files is **.pfm**.  Examples can be found here: https://github.com/mgledi/DiffLogo/tree/master/inst/extdata/pfm.

### PWM
A PWM file consists _A_ lines and _M_ tab separated columns, where _A_ denotes the number of symbols of the alphabet and _M_ denotes the length of the motif. The _A_ lines are sorted lexicographically according to the one-letter-code of the bases or amino acids. Allowed alphabet sizes are 4 and 20, where an alphabet size of 4 implies the DNA alphabet and an alphabet size of 20 implies the amino acids alphabet. The RNA alphabet is currently not supported for this file format. Each column must sum up to 1. An error is reported when a number can not be parsed or a column sums not up to one. The file extension indicating PWM files is **.pwm**.  Examples can be found here: https://github.com/mgledi/DiffLogo/tree/master/inst/extdata/pwm.