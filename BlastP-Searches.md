BlastP is the program hosted by NCBI that we recommend for sequence-similarity search. It can be found here:
https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastp&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome 

This is what the search query submission page will look like:
![](https://github.com/WoldringLabMSU/Ancestral-Sequence-Uncertainty/blob/0a13b7c32043a1ba1adfde8e31f1e85df30eef9e/BlastP%20Search%20Input.png)

It is recommended that under the category "Choose Search Set", cloning vectors, synthetic constructs, and other non-natural sequences be excluded, as they can introduce bias. Note that the box indicating "exclude" must be checked for each source that you wish to exclude, otherwise results will instead be limited to that source. Under the "Additional Parameters", section the "Max target sequences" should be increased to 1,000 or more, depending on the organism. Additionally, the "Expect threshold" is the name for the "e-value" parameter.

This is what results from a BlastP search will look like:
![](https://github.com/WoldringLabMSU/Ancestral-Sequence-Uncertainty/blob/ee84d5ca80daf306dbfbdc6fa2804b575452e3fc/BlastP%20Results%20unfiltered.png)

Note that the application of the filter for cloning vectors has removed ~800 candidates. That's a lot of avoided bias!
![](https://github.com/WoldringLabMSU/Ancestral-Sequence-Uncertainty/blob/ee84d5ca80daf306dbfbdc6fa2804b575452e3fc/BlastP%20Results%20filtered.png)

The results can be downloaded as a multifasta using the "Download" option. 