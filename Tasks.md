# General

* Drug target check

* Check module overlap variation in general:
    * Size
    * Connectedness

# Detailed

* For the drug targets I need to check if the possible targets vary when we go from gene level to the protein or proteoform level.
If it stays as target in both levels, then yes. Somehow the proteoform modules should say that the target.

We start with a list of drug targets, then we want to know if a protein makes a good target in a disease. Usually the targets are selected from databases at gene level.
Then, what happens if we check specific information of the proteoforms, and try to verify if the drugs still make a good target for the disease.

A question arises here, how are proteoform modules built. 

* Disease module variation.
    * Size variation
    * Bridge edges variation
    * Reduction of overlap size
    * Overlap stays and involves only modified proteins


# Notes

For each topic, I need to check the big picture and then give particular examples. 
I need to find out the trend and then show examples. 

About what:

* The size of the modules varies
* The number of bridge edges varies
* Cases where the overlap involves only modified proteins. Pointing out to important signaling mechanisms.

# Library functions required

### Get the data
* Read data from PheGenI
* Read data from Chebi
* Read data from Diseases of Jensen lab

### Get numbers from the data
* Get sizes of modules
* Get size variation of modules across levels
* Get number of edges between two modules

### Select particular examples
* Select examples of module size variation
* Select examples of connected ness variation between two modules
* Select examples of overlap reduction by a percentage

### Make figures
* Make a scatter plot
* Plot two modules across levels
