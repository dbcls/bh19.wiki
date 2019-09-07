# Interpretable learning 

## Aim
The working group on Interpretable Learning explored methods to generate predictive models that can also generate an explanation.

## Introduction

There are several machine learning methods that utilize Linked Data, or knowledge graphs, to generate predictions of biologically meaningful relations, provide similarity-based operations such as approximate searches or clustering, or generate features for other machine learning models. These methods include knowledge graph embeddings (), graph convolutional neural networks (), and others (). The majority of these methods utilizes neural network models or other vector space operations and are not easily amenable to generating explanations of why a prediction has (not) been made.

There are several machine learning methods that result in interpretable models. We consider a model to be interpretable if it provides a symbolic description that is directly supporting the predictions. Logic programs are the most common form of such symbolic descriptions. Consequently, we tested the application of inductive logic programming and probabilistic knowledge representation and reasoning methods. 

## Markov Logic

We explored the use of Markov Logic Networks for predictive analysis on knowledge graphs in biology. 
Markov logic defines a probability distribution over model structures...

Our application was to predict protein-protein interactions where the test dataset came from String database. There are quite large memory requirements for these tools, so data size had to be limited for now. We used `E coli` as our target because there is a relatively low number of proteins and interactions for E coli in String. 

These methods worked quite well and predict interactions, with a likelihood. 

Todo:
Need to explore some of the different sampling and prediction methods.

## Decision Trees

## Code

https://github.com/bio-ontology-research-group/interpretable-learning/