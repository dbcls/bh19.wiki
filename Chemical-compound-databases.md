# Chemical compound databases

## Members
- Evan Bolton
- Chihiro Higuchi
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

### Nikkaji
We have obtained the specification of Nikkaji RDF, and have developed a python script to convert the original Nikkaji (in JSON format) to RDF format. We tested the script on a portion of Nikkaji JSON data and confirmed that the output is in accordance with the specification.
In the process of testing, we found  many tricky structures, for example, LISP-like lists of compound names.
We decided to discard the structure and order information of names for easier searching of names.

## Write a conclusion

The working group made a solution for the problem.

## Write up any future work

Future!

