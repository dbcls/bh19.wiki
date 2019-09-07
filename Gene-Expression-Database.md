# Gene Expression Database
## Members
- Hiromasa Ono [https://orcid.org/0000-0001-8675-963X](https://orcid.org/0000-0001-8675-963X)
- Hidemasa Bono [https://orcid.org/0000-0003-4413-0651](https://orcid.org/0000-0003-4413-0651)
- Takeya Kasukawa [https://orcid.org/0000-0001-5085-0802](https://orcid.org/0000-0001-5085-0802)
- Takeru Nakazato [https://orcid.org/0000-0002-0706-2867](https://orcid.org/0000-0002-0706-2867)
- Shuya Ikeda [https://orcid.org/0000-0002-1357-5159](https://orcid.org/0000-0002-1357-5159)
- Kakeru Yokoi **NA**
- Naoya Oec **NA**

## State the problem you worked on

- Make gene expression data reusable!
- 

## Give the state-of-the art/plan
- Refining reference expression datasets for gene expression analysis
    - Development of RefEx Version 2
        - RefEx (https://refex.dbcls.jp/) is a webtool to make it easy to browse the reference data for gene expression
        - Preparation and validation of on-going expression datasets (GTEx V8, Fruit fly, rice and Silkworm) for RefEx V2
- Make an index of public gene expression databases (NCBI Gene Expression Omnibus, EBI ArrayExpress and DDBJ Genomic Expression Archive).
- Making cell lines description of BioSample metadata to be semantic.

## Describe what you have done/results starting with The working group created...
- Refining reference expression datasets for gene expression analysis
    - Completed to make a list of scheduled to be published the metadata of gene expression datasets in RefEx V2
    - Found errors and bugs in CWL workflows for data processing, but now fixed
    - Discussed and plan to deposit in NBDC Database archive
    - Finished the draft ver documentation of "The rules for FANTOM5 sample annotation and curation" (in review)
    - Reference expression dataset of silkworm (*Bombyx mori*) with metadata was constructed and submitted to NBDC DBarchive.
- Expression DB Integration


- Make gene expression data reusable!


- BioSample Metadata Curation
  - Evaluated automatic ontology mapping by EBI service Zooma, using ChIP-Atlas vocabulary as initial input data.
  - About 40% of the input were mapped with confidence score "High".
  - Mappings with confidence score "Good" or "Medium" for about 20% of the input were manually confirmed to be valid.
- DBCLS SRA - search engine for public NGS data
    - Constructed SPARQL for searching SRA data by sample species including child taxonomies.
    - Hacked codes to visualize statistics of SRA by project type, sequencing platforms, and sample taxonomy.
- Indexing workflow for All of gene expression (AOE) https://aoe.dbcls.jp/ was updated for new DBCLS SRA API (JSON).
    - AOE index was updated using brand new workflow codes.


## Write a conclusion
- Gene expression data became more usable.

- One solution we propose is to launch TogoeX, an application that integrates the functions of RefEx and AOE, which allows you to browse, search and reuse gene expression data and those of sample information at once. 
## Write up any future work
- BioSample Metadata Curation
  - Send feedback to Zooma to help the improvement of automated ontology mapping.
  - Try datasets from other experiments such as RNA-seq.
- Keep gene expression data reusable!

## References
-

---

as of 2019-09-07-12:00