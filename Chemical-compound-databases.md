# Chemical compound databases

## Members
- Evan Bolton
- Chihiro Higuchi https://orcid.org/0000-0003-2808-2813
- Tatsuya Kushida
- Yuka Tateisi https://orcid.org/0000-0002-3813-5782
- Tetsuo Katsuragi
- Hideki Hatanaka https://orcid.org/0000-0002-0587-2460

## State the problem you worked on
- RDFization of DruMAP (drug metabolism/pharmacokinetics database)
- Nikkaji (chemical compound dictionary (ja/en))
  - Its RDF has changed as the provider 

## Give the state-of-the art/plan

The working group has a plan...

## Describe what you have done/results starting with The working group created...
### DruMAP
DruMAP is drug metabolism / pharmacokinetics database developped by National Institutes of Biomedical Innovation, 
Health and Nutrition (NIBIOHN). It works on https://drumap.nibiohn.go.jp/ currently. In this time, we carried out RDFization of DruMAP database to integrate NBDC RDF portal for advanced analysis. In this RDFization, we selected 
suitable URIs with reference to the notation of PubChem RDF. This hackathon’s goal is to complete the [RDF schema diagram](https://drive.google.com/file/d/1VC0nB338S1-dWjCvAap_GhRr9ag6EceY/view?usp=sharing).

### Nikkaji
We have obtained the specification of Nikkaji RDF, and have developed a python script to convert the original Nikkaji (in JSON format) to RDF format. We tested the script on a portion of Nikkaji JSON data and confirmed that the output is in accordance with the specification.
In the process of testing, we found  many tricky structures, for example, LISP-like lists of compound names.
We decided to discard the structure and order information of names for easier searching of names.
We defined a newly created [schema](https://drive.google.com/file/d/1EUJL3DLyCscYgOiWWve8Ms6ZV_DKa98z/view?usp=sharing) in the form of a schema diagram.

We also compared Nikkaji and PubChem and found non 1-to-1 correspondence. The list of such entries were shared, and the inconsistencies were classified.

* The first group (“2 or 3 Nikkaji entries for a CID”) were investigated. They are stereoisomers, so either Nikkaji entry should link to another CID. A problem is that cis/trans ambiguity is not represented in Nikkaji MOL files.
* The second group (“2 Nikkaji entries for a structure”) and the third (“2 Nikkaji entries have the same name”) will be handed to the Nikkaji curators.

## Write a conclusion

The working group made a solution for the problem.

## Write up any future work

Future!

