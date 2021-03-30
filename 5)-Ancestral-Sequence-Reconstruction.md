Now that we have a final version of the sequences representing the family we wish to conduct ASR on, we can use `GFP_Final.fasta` to do ASR with IQ-Tree. This process can take several hours but should output eleven files. 
* `GFP_Final.fasta.bionj`
* `GFP_Final.fasta.ckp.gz`
* `GFP_Final.fasta.clstr`
* `GFP_Final.fasta.contree`
* `GFP_Final.fasta.iqtree`
* `GFP_Final.fasta.log`
* `GFP_Final.fasta.mldist`
* `GFP_Final.fasta.model.gz`
* `GFP_Final.fasta.splits.nex`
* `GFP_Final.fasta.state`
* `GFP_Final.fasta.treefile`

Seven of these are the same as a simple tree-building run, but two are of interest to us. First is `GFP_Final.fasta.state` which contains the posterior probabilities of all amino acids at all positions for all ancestral nodes. It's a massive text file but is full of useful information. The second is `GFP_Final.fasta.contree` which displays the numbering scheme for the internal nodes such that a particular ancestor can be found in the `.state` file.