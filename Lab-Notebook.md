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

##2015-01-13
### **hmm.py**
module for building hmm model and making predictions.

##2015-01-14
### cross-validation on training data (files under *exp/2015-01-14*)
- randomly split data into training set (80%) and testing set (20%), evaluate the prediction. Repeat 10 times.
- result

repeat|false positive | false negative
------|---------------|---------------
 1|0.458333333333 |  0.25
2|0.520833333333 |  0.269230769231
 3|0.489795918367 |  0.333333333333
 4|0.354166666667 | 0.365384615385
 5|0.435897435897 |  0.213114754098
 6|0.434782608696 |  0.296296296296
 7|0.411764705882 |  0.326530612245
 8|0.46           |  0.3
 9|0.32           | 0.24
10|0.307692307692 |  0.291666666667
- hmm model generated based on the whole training dataset is saved for further experiments.

##2015-01-15
###update code
We use Viterbi algorithm to predict the region sequence of a peptide sequence, which is quite time-consuming. Since the maximum length of signal peptide in training data is 68, we limit the maximum length of peptide sequence to 100.

###cross-validation on training data (files under *exp/2015-01-15*)
- use 5-fold crossvalidation to compute the averate error rate. Compute the average error rate of tm and non_tm data separately.
- result: TM false positive 0.497676236045 false negative 0.259065934066

NonTM false positive 0.433467160166 false negative 0.27352982867

###Transition and emission matrix built from whole training data
![transition matrix](https://github.com/yunyizhu/sigpeptide/blob/master/exp/2015-01-15/transition.png)
![emission matrix](https://github.com/yunyizhu/sigpeptide/blob/master/exp/2015-01-15/emission.png)
##2015-01-16
###update code
Sequences downlowed from database contain letters other than normal amino acid symbols, which should be handled before making prediction on. So when reading in a sequence, '\*' is deleted, '*B*' is randomly replaced by '*N*' or '*D*' and '*Z*' is randomly replace by '*Q*' or '*E*'. (first step of **Controls for correctness** :) )

###test on synthetic data (files under *exp/2015-01-16*)
- 100 peptide sequences of length 100 are randomly generated. The occurrence of every amino acid in each position is the same. 
- 100 peptide sequences of length 100 are generated according to signal peptide model.
- 100 peptide sequences of length 100 are generated according to non-signal peptide model.
- Ratios of peptides predicted to be signal peptides in the above datasets are: 0.18 in the first dataset, 0.73 in the second dataset, 0.44
- **Need to explain:** Why the false positive rate on training data is so high?

###test on mouse genome (files under *exp/2015-01-16*)
- A total of  111,263 peptides are predicted using our model.
- Result: 

tm false positive 0.520924369748 false negative 0.264857881137

nontm false positive 0.222034284227 false negative 0.233283803863
- We observe a high false positive in TM peptides, which is expected since a transmembrane region resembles h-region of signal peptide.

##2015-01-17

###test on human genome (files under *exp/2015-01-17*)
- A total of  216,229 peptides are predicted using our model.
- Result: 

tm false positive 0.465480208653 false negative 0.235251274581

nontm false positive 0.208058380968 false negative 0.232043448744

＃＃2015－03－17
remove redundancy in genomics data

##test on human genome
tm false positive 0.471127492676 false negative 0.252677205507

nontm false positive 0.257922922444 false negative 0.235900033772


##test on mouse genome
tm false positive 0.441536458333 false negative 0.264304171281
nontm false positive 0.242908100667 false negative 0.234323432343