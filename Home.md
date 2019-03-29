# DMR Decision Tree Documentation

## Summary
This respository provides a Matlab implementation of the decision tree derived in [1] which can be applied to predict the best-performing algorithm for identification of differentially methylated regions (DMRs) from bisulfide sequencing data (BSSEQ).

The following algorithms were investigated
1. metilene [5]
2. MethlyScore
3. MethylKit [2]
4. MOABS [8]
5. DMRcate [7]
6. defiant [3]
7. BSmooth [4]
8. MethylSig [6]

The performances of these algorithms has been investigated in [1] in the context of BSSEQ data from plants. A decision tree has been derived predicting the optimally perfoming algorithm based on the F1-score. This repository provides code for applying this decision tree to new data.

## Requirements
The code requires Matlab. The data has to be provided in a standardized format as described here.

## Code example
The following steps have to be performed to analyze your data and for suggesting a DMR algorithm.

## Literature
[1] C. Kreutz, N. Can, R. Schulze Bruening, E. Neumann, N. F. Pozo, S. Rensing. 
A Benchmark Study for Detecting Differentially Methylated Regions from Bisulfite Sequencing Data. _in preparation_.

[2] Akalin, A., Kormaksson, M., Li, S., Garrett-Bakelman, F. E., Figueroa, M. E., Melnick, A., Mason, C. E. (2012). methylKit: a comprehensive r package for the analysis of genome-wide DNA methylation profiles. _Genome Biology_, 13(10),
R87.

[3] Condon, D. E., Tran, P. V., Lien, Y.-C., Schug, J., Georgieff, M. K., Simmons, R. A., Won, K.-J. (2018). Defiant: (DMRs: easy, fast, identification and ANnoTation) identifies differentially methylated regions from iron-deficient rat hippocampus. _BMC Bioinformatics_, 19(1).

[4] Hansen, K. D., Langmead, B., Irizarry, R. A. (2012). BSmooth: from whole genome bisulfite sequencing reads to differentially methylated regions. _Genome Biology_, 13(10), R83.

[5] Juehling, F., Kretzmer, H., Bernhart, S. H., Otto, C., Stadler, P. F., Hoffmann, S. (2015). metilene: fast and sensitive calling of differentially methylated regions from bisulfite sequencing data. _Genome Research_, 26(2), 256–262.

[6] Park, Y., Figueroa, M. E., Rozek, L. S., Sartor, M. A. (2014). MethylSig: a whole genome DNA methylation analysis pipeline. _Bioinformatics_, 30(17), 2414–2422.

[7] Peters, T. J., Buckley, M. J., Statham, A. L., Pidsley, R., Samaras, K., V Lord, R., Clark, S. J., Molloy, P. L. (2015). De novo identification of differentially methylated regions in the human genome. _Epigenetics & Chromatin_, 8(1), 6.

[8] Sun, D., Xi, Y., Rodriguez, B., Park, H., Tong, P., Meong, M., Goodell, M. A., Li, W. (2014). MOABS: model based analysis of bisulfite sequencing data. _Genome Biology_, 15(2), R38.