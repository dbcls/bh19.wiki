# BioHackrXiv submission

[BioHackrXiv](https://biohackrxiv.org/) is a preprint server for the
Biohackathons, Biogatherings, and Biocodefests. The idea is that
anything you think worth reporting can become a (short and sweet)
citeable publication.

The recommended submission path is to write a document in markdown
and push it to a git server. An example with figure and bibliography
can be found [here](https://github.com/journal-of-research-objects/Example-BioHackrXiv-Paper). Follow the [author instructions](https://github.com/dbcls/bh19/wiki/Author-instructions).

To generate a PDF, paste the repo URL into the
[previewer](http://biohackrxiv.genenetwork.org/). Next hit 'Compile
paper' and you should get a PDF. Any errors will be displayed. For example, you can paste the following 
link into the previewer

    https://gitlab.com/genenetwork/example-biohackrxiv-paper

or 

    https://gitlab.com/genenetwork/example-biohackrxiv-paper.git

As long as it contains a paper.md and optional paper.bib file. Similarly a github link can be used. Note that Firefox and Chrome browsers are known to work.

Note: The preprint server converts markdown to PDF with pandoc. Pandoc can also be run by hand. The code that invokes pandoc can be found [here](https://github.com/pjotrp/whedon-api/blob/master/workers.rb). 

Once your paper is ready you can submit the PDF to
https://biohackrxiv.org/!  This will send it into the editorial
pipeline.

After acceptance your publication will get a DOI that can be cited
by others.
