### Alignments
Alignment files are allowed to contain several tab separated columns. The first column must contain the sequences representing the motif. These sequences must all be of the same length. The length of the first sequence is taken as the reference length. An error is reported when another sequence has a different length. Empty lines are allowed. File endings indicating an alignment file are **.txt**, **.text**, **.alignment**, and **.al**. Example files can be found here: https://github.com/mgledi/DiffLogo/tree/master/inst/extdata/alignments.

### Fasta
See https://en.wikipedia.org/wiki/FASTA for a description of the popular FASTA format. DiffLogo.com handles FASTA files very similar to Alignments. The defined sequences in the file must all be of the same length. The length of the first sequence is taken as the reference length. An error is reported when another sequence has a different length. File endings indicating an alignment file are **.fa** and **.fasta**. Example files can be found here: https://github.com/mgledi/DiffLogo/tree/master/inst/extdata/alignments.

### PFM

### Homer
http://homer.salk.edu/homer/ngs/formats.html

### PWM
A PWM file consists _A_ lines and _M_ tab separated columns, where _A_ denotes the number of symbols of the alphabet and _M_ denotes the length of the motif. Each column must sum up to 1. An error is reported when a number can not be parsed or a column sums not up to one. File ending that indicating an alignment file are **.pwm**.  Examples can be found here: https://github.com/mgledi/DiffLogo/tree/master/inst/extdata/pwm.