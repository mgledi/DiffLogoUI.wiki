### Alignments
Alignment files are allowed to contain several tab separated columns. The first column must contain the sequences representing the motif. These sequences must have equal lengths. The length of the first sequence is taken as the reference length and an error is reported when an other sequence has a different length. Empty lines are allowed. File extensions indicating alignment files are **.txt**, **.text**, **.alignment**, and **.al**. Example files can be found here: https://github.com/mgledi/DiffLogo/tree/master/inst/extdata/alignments.

### Fasta
See https://en.wikipedia.org/wiki/FASTA for a description of the popular FASTA format. DiffLogo.com handles FASTA files very similar to Alignments. The given sequences in the file must all be of the same length. The given sequences not be wrapped, i.e. each sequence is on exactly one line. The length of the first sequence is taken as the reference length. An error is reported when another sequence has a different length. File endings indicating an alignment file are **.fa** and **.fasta**. Example files can be found here: https://github.com/mgledi/DiffLogo/tree/master/inst/extdata/alignments.

### PFM
A PFM (Position Frequency Matrix) file consists _A_ lines and _M_ tab separated columns, where _A_ denotes the number of symbols of the alphabet, _M_ denotes the length of the motif, and the _A_ lines are sorted lexicographically. Each value must be an integer value. An error is reported when a number can not be parsed or a value is not an integer value. The file extension indicating PFM files is **.pfm**.  Examples can be found here: https://github.com/mgledi/DiffLogo/tree/master/inst/extdata/pfm.

### Homer
The Homer toolbox is designed for the analysis of next-generation sequencing data and the discovery of sequence motifs (http://homer.salk.edu/homer/).
The Homer toolbox introduces the Homer file format (http://homer.salk.edu/homer/ngs/formats.html).
The file extension indicating Homer files is **.motif**.  Examples can be found here: http://homer.salk.edu/homer/motif/HomerMotifDB/homerResults.html.

### PWM
A PWM file consists _A_ lines and _M_ tab separated columns, where _A_ denotes the number of symbols of the alphabet, _M_ denotes the length of the motif, and the _A_ lines are sorted lexicographically. Each column must sum up to 1. An error is reported when a number can not be parsed or a column sums not up to one. The file extension indicating PWM files is **.pwm**.  Examples can be found here: https://github.com/mgledi/DiffLogo/tree/master/inst/extdata/pwm.