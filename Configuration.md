WebDiffLogo can be configured as follows. There are a number of properties for the mode of motif analysis as well as the visualization of the result.

### Method for height of a stack
The user is able to select the measure for the quantification of symbol distribution differences which determines the heigth of each symbol stack in the difference logo. Depending on the measure, different properties are emphasized. There are the following measures.

#### Shannon-Divergence
The  Jensen–Shannon  divergence  is  a  measure  for  the  difference  of  two  probability  distributions based on information theory.  The Jensen–Shannon divergence at position

\inference{ \Gamma \vdash x_0 : T_0 \enspace \Gamma \vdash x_1 : T_1 \thinspace ... \thinspace \Gamma \vdash x_n : T_n \enspace \Gamma \vdash x_n : T_{n+1} \enspace }{ \Gamma \vdash {\bf match} \enspace x_0 : T_0 \enspace : \sqcap _{1\geq n \geq x+1} T_n }[MatchExpression]

This measure is symmetric and limited to [0, 1]. This measure especially emphasizes large distribution differences.

#### Sum of absolute probabilitiy differences
#### Sum of absolute IC differences
#### Loss of absolute IC differences

### Method for height of a symbol
The user is able to select the measure for the determination of symbol sizes in the difference logo. Depending on the measure, different properties are emphasized. There are the following measures.

#### Normalized difference of probabilities
#### Difference of ICs

### Display sequence logos
If checked, the sequence logos of the input motifs will be displayed on top of the table of difference logos. This option applies only in case of more than two input motifs.

### Calculate position-wise p-values
If checked, p-values for the significance of motif differences are calculated and displayed. More specifically, for each pair of input motifs and for each aligned motif position a permutation test is applied to calculate the p-value for the null hypothesis that both sets of given symbols are sampled from the same symbol distribution. The significance of the according symbol stack of the according difference logo is displayed with an asterisk for a p-values smaller than 0.05, two asterisks for a p-value smaller than 0.01, and three asterisks for a p-value smaller than 0.001.

### Display cluster tree
if checked, the cluster tree is displayed on top of the table of difference logos. This option applies only in case of more than two input motifs and if the clustering of motifs is enabled.

### Enable motif clustering
If checked, the input motifs will be clustered by their overall similarity. This option applies only in case of more than two input motifs. The clustering of motifs has the advantage that similar motifs are placed close to each other and dissimilar motifs are placed apart to each other. The resulting table of difference logos is more clearly arranged and it is possible to detect subsets of similar motifs by eye.
