# Hackathon log

So I won't forget...

## Interpretable learning

Explore the use of Markov Logic Networks (LoMRF) for predicting PPIs. Also tested ProbCog. Test dataset came from String. There are quite large memory requirements for these tools, so data size had to be limited for now. I used E coli because they have low number of proteins and interactions in String. These methods worked quite well and predict interactions, with a likelihood. Need to explore some of the different sampling and prediction methods.

Code: https://github.com/bio-ontology-research-group/interpretable-learning/tree/master/markov

Also worked on first order logic decision tree induction with Nuria. The methods are useful for link prediction and other types of analysis. Nuria fixed some code and got a Python implementation running. Worked on the yeast dataset and the output are rules that can be used for prediction. Tried to convert the E coli example from the Markov Logic test to the TILDE-required format but failed; found some good documentation and identified the issues, can be fixed.

Code: https://github.com/bio-ontology-research-group/interpretable-learning/tree/master/tilde

Worked with Nuria.

## Challenge

Worked on defining a framework to run prediction/evaluation challenges for machine learning (and other) models using SPARQL endpoints. The main idea is to define an endpoint and a SPARQL query that retrieves pairs or triples, allow people to submit new (predicted) pairs/triples, and evaluate over time which of the predictions became true. To achieve this goal, the SPARQL query is re-run in frequent intervals (e.g., monthly) and the predictions are evaluated continuously against the triples that became true (or false) at a later time.

The queries that define the two current "challenges" are on http://biohackathon.org/rest/ in a SPARQlist (https://github.com/dbcls/sparqlist).

Worked with Maxat, Jerven, Toshiaki.

Available at http://challenge.biohackathon.org. Code available at https://github.com/bio-ontology-research-group/biochallenge.

## Common Workflow Language

Learned about CWL workflows and the tools surrounding the CWL infrastructure. Learned how to run cwltool. Later worked with toil on a slurm cluster. Found some bugs which we fixed live in the code, but which have now been fixed in develop branch of toil, will run with next release.

Learned from Michael Crusoe and Tazro.

## Metagenomics

Had some good chat with Miguel on metagenomics and explored options of adding DeepGOPlus predictions into metagenomics assemblies/workflows for Tara Oceans.

Metagenomics assembly for Tara Oceans we looked at is https://www.ebi.ac.uk/metagenomics/studies/MGYS00002008.
The pipeline used for the assembly is at https://www.ebi.ac.uk/metagenomics/pipelines/4.1. CWL for the pipelines are at https://github.com/EBI-Metagenomics/ebi-metagenomics-cwl/tree/master/workflows.

Learned from Miguel.

## FLOPO and Plant Phenotypes

Released a new version of FLOPO after requests from Hiroshi; FLOPO now includes classes for seed weight.
In the process, found a bug in PATO (https://github.com/pato-ontology/pato/issues/265) which causes some classes in FLOPO to become unsatisfiable. Waiting for PATO to fix this upstream.

Discussed a bit the ontology model for agriculture, mainly the soy bean usecase the ontology group was working on.

Worked with Hiroshi, Claus, and the ontology group.