# KG-Embeddings As A Service(KGAAS)
Members
* [Mona Alshahrani](https://orcid.org/0000-0002-9848-8248)
* [Robert Hoehndorf](https://orcid.org/0000-0001-8149-5890)
##
Knowledge graph embeddings methods are the state-of-the-art methods for knowledge graphs learning and prediction. However, such methods are available as standalone packages with specific hardware and software requirements and tricky hyper-parameters settings for non-expert users. The aim of this project is to make knowledge graph widely available as a service and easy to use for a wider audience. The main task was to create an automated pipeline to run the input graph (in RDF) with the selected KG model. During #BioHack19, We work to implement the following 
## Functionalities (work under progress)
* Process the graph in a generic format that makes easy for several embedding methods to use
* Combine around 13 models for model training and prediction
* Run the selected model
* Generate and send embeddings to user
* Predict and output entities/links with respect to selected model 

Our plans for future project is create a web interface to allow the user to upload the knowledge graph, select the model with some brief comments/guidelines about the most essential hyper-parameters for each model. Finally , we will make it available to run using docker and Common Workflow Language (CWL).