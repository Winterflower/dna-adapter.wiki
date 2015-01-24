Welcome to the DNAdapter wiki!
This page will contain up-to date documentation on the internals of the DNAadapter codebase.
If you want to contribute to the DNAdapter, have a read through these pages. If something is unclear
or poorly explained, please feel free to email me at camillamon[at]gmail.com or info[at]winterflower.net.


## The Preprocessing Module
***

Let's explore the preprocess module function by function. You will need the following:

* A text editor you like working in (I use vim or Atom)
* Python 2.7 installed on your machine
* knowledge of how to run Python scripts and how to work in the interactive Python shell

### generate_kmers
Purpose: Generates a list of all possible words of length k from the DNA nucleotide alphabet
Arguments: k, the length of the kmer
Usage example:

```python
import preprocess as pr

#generate all possible DNA 2-mers
print pr.generate_kmers(2)

['AA', 'AC', 'AG', 'AT', 'CA', 'CC', 'CG', 'CT', 'GA',
 'GC', 'GG', 'GT', 'TA', 'TC', 'TG', 'TT']

```

### revcomp(seq)
Purpose: Generate the reverse complement of a DNA sequence in the 5' to 3' direction
Arguments: The DNA sequence as a string

Returns: The reverse complement DNA sequence as a string

Usage example:

```python
pr.revcomp('AAAT')
'ATTT'
```
