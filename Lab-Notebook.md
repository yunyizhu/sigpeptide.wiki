## 2015-01-08
### Project plan
We are going to build a classifier based on Hidden Markov Model. The region types (*n*,*c*,*h*,*C*,*o*) are the latent states, and amino acid types are the emissions.

###To do
- Write a python module **data_reader** to read from files and format datasets. ~~A dataset will be presented by a 2D string array. One row for one peptide. The first column is amino acid sequence, second is region type sequence and third is class (0 for non-signal peptide and 1 for signal peptide).~~(Done! See the note on 2015-01-11)
- Write a module to build a hmm based on training data. 
- Write a module to predict signal peptides.
- Collect proteome data.

## 2015-01-11
### **data_reader.py**
If working under directory *src/*, **data_reader.read_training_data**('training_list.txt') returns a 2D numpy array containing all the training data. One row for one peptide. Columns are in the order of amino acid sequence (char list), region type sequence (char list), numbered region type sequence(string list), signal/non\_signal type(int, 1 for singal and 0 for non\_signal) and tm/non\_tm type(int, 1 for tm and 0 for non\_tm). For example, the row corresponding to the first peptide in the file '*s0.faa*' looks like array([ ['M', 'P', 'F', 'G', 'K', ...],['n', 'n', 'n', 'n', 'n', 'n', 'h', 'h', 'h', ...],['n1', 'n4', 'n5', 'n6', 'n7', 'n8', 'h1', 'h8', 'h9', 'h10', 'h11', ,...],1, 0], dtype=object). Because the data type is numpy.narray, row and column manipulations are easy. For more details, see *data_reader.py* and *README.md* under directory *src/*.

### summary of training data (files are under *exp/2015-01-11*)
- number of peptides: negative non_tm 1087, negative tm 247, positive non_tm 1275, positve tm 45, total 2654.
- region length distribution of training data
![](https://github.com/yunyizhu/sigpeptide/blob/master/exp/2015-01-11/region_length_distribution.png)

### The hidden markov model
Similar to reference 2,  except that the maximum length of h-region is 18. So h-region has 18 states. There is a transition from h1 directly to h2-h14.
![model](https://github.com/yunyizhu/sigpeptide/blob/master/exp/hmm_model.png)

### Sequence Logo

With the sequence data of 1300+ single peptide, the logo is:
![Sequence  Logo](http://weblogo.berkeley.edu/cache/file2UyMRq.png)

It's a bit different form those in `_The first method was based on neural networks. SignalP 1.0_`.

##2015-01-14
###