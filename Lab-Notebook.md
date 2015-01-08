##2015-01-08
###Project plan
We are going to build a classifier based on Hidden Markov Model. The region types (*n*,*c*,*h*,*C*,*o*) are the latent states, and amino acid types are the emissions.

###To do
- Write a python module **data_reader** to read from files and format datasets. A dataset will be presented by a 2D string array. One row for one peptide. The first column is amino acid sequence, second is region type sequence and third is class (0 for non-signal peptide and 1 for signal peptide).
- Write a module to build a hmm based on training data.
- Write a module to predict signal peptides.
- Collect proteome data.