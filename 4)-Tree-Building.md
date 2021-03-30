After the sequences have been trimmed and cleaned, an initial tree can be built. IQ-Tree was used to build a tree using the file "GFP_Inital.fasta", with 10,000 bootstraps. Tree-building with IQ-Tree results in seven files: 
* `GFP_Inital.fasta.bionj`
* `GFP_Inital.fasta.ckp.gz`
* `GFP_Inital.fasta.iqtree`
* `GFP_Inital.fasta.log`
* `GFP_Inital.fasta.mldist` 
* `GFP_Inital.fasta.model.gz` 
* `GFP_Inital.fasta.treefile `

Of these seven, only two are of immediate interest, `GFP_Inital.fasta.log` contains information about the run, including the model used for the family, computational time, and any error messages. `GFP_Inital.fasta.treefile` is a phylogenetic tree, and is the primary file of interest. Examine the tree to identify areas where sequences can be removed or need to be supplemented. Then, in a copy of the `GFP_Inital.fasta`, which has been called `GFP_Intermediate.fasta` in this example, remove and add sequences as needed. If a large number of sequences are being added, often the simplest option is to add the new sequences to `GFP_Intermediate.fasta` and treat it as a new download from NCBI BlastP. In this case, we have enough sequences, but some can be removed. After a few unnecessary sequences were deleted (unnecessary because even though they display sequence similarity, they do not contribute meaningfully to the tree) `GFP_Intermediate.fasta` was ready for ASR. It is best practice to remove all gaps and re-align the file because the removal of sequences can affect the alignment. This aligned version of `GFP_Intermediate.fasta` was called `GFP_Final.fasta` because MUSCLE will not overwrite its input file with an aligned version.