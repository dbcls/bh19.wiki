# Projects

I worked on these topics:

## Interpretable learning

Explore the use of Markov Logic Networks (LoMRF) for predicting PPIs. Also tested ProbCog. Test dataset came from String. There are quite large memory requirements for these tools, so data size had to be limited for now. I used E coli because they have low number of proteins and interactions in String. These methods worked quite well and predict interactions, with a likelihood. Need to explore some of the different sampling and prediction methods.

Code: https://github.com/bio-ontology-research-group/interpretable-learning/tree/master/markov

Also worked on first order logic decision tree induction with Nuria. The methods are useful for link prediction and other types of analysis. Nuria fixed some code and got a Python implementation running. Worked on the yeast dataset and the output are rules that can be used for prediction. Tried to convert the E coli example from the Markov Logic test to the TILDE-required format but failed; found some good documentation and identified the issues, can be fixed.

Code: https://github.com/bio-ontology-research-group/interpretable-learning/tree/master/tilde

## Challenge

Worked on defining a framework to run prediction/evaluation challenges for machine learning (and other) models using SPARQL endpoints. 