**Align step**

[Here](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.xml#RvVRNb6NADP01HDfiI%2BnHdZNse8hqt81h2%2BMUHJhqwGgwBfrrOwRPBoQStVK1J%2Fwe9oz9bI8XrfP2Tosy%2B40JKC%2F0k9aLNl4YBtHq1nx6phuY62A5EKmWCTs5Yi%2FfgUmf2VomUE0cCVGRLKdkjEUBMU04oTU2U7cDqumtpUhhRuxjoebsP5lQNrA34bXj70Gmmb05uOKCc2GduZIqEwk2IyraetFaI9Jg5e0aVC%2Be1WWI%2B3Xm7ykxDQV9JqAJDw9%2Fltvn3e0h3%2Bwe3%2Bs73%2F%2FBzaioswVDYupniJoyTLEQauvYnxrrIoH%2BVN%2BgjHJlzMCY0Ep6GtnPvctixWjTcsQRdBYUpLunMRhF9dCFHZGNewWijsdF1ISGctnuEEvOY6ivL%2BqsbExVWOsYLmhlx0%2FoFOiCX3hqrtkKwBxM3iZOgxIk36Z5CB7P9OTnOmgMbuIXGsrnvglV802LlzjtJ18qs0ezbitlNqnvapNJgn0pjhI0ZpmnveVjQRO0l5WcV24DeBH4JVgybNxaBXZXstFKWb9vlyqcSfVXlqAXsRLVXCk39cH%2FUetqKle0%2Bpxcq6%2FLZaB7ho7%2FRo95tP0A) is the scheme of align step.

**Input**: bcg files

**Output**:
* nwk files can be viewed by MEGA, FigTree and other tree viewers. MEGA was tested for displaying Gene Support Index (GSI) on the branches of phylogenetic trees.
* mytest1.log = a text file containing logs (what happened during execution of program)
* mytest1.UBCG_concat.codon.label.nwk = A Newick file based on UBCG gene set, codon alignment, 50% filtered, labeled with full label
* mytest1.UBCG_gsi(92).codon.50.label.nwk= A newick file based on UBCG + Gene Support Index (GGI) values with full label
* mytest1.concat.codon.50.label.fasta = A FASTA file containing multiple alignments of UBCG genes, codon aligned, 50% filtered with full label
* mytest1.concat.codon.50.zZ.fasta = A FASTA file containing multiple alignments of UBCG genes, codon aligned, 50% filtered with zZ+Unique id+zZ
* mytest1.secY.codon.50.label.nwk = A newick file based on a single gene (secY), codon aligned, 50% filtered with full label
* mytest1.secY.codon.50.zZ.nwk = A newick file based on a single gene (secY), codon aligned, 50% filtered with zZ+Unique id+zZ
* mytest1.align.secY.codon.50.label.fasta = A FASTA file containing multiple alignment of a single gene (secY), codon aligned, 50% filtered with full label
* mytest1.align.secY.codon.50.zZ.fasta = A FASTA file containing multiple alignment of a single gene (secY), codon aligned, 50% filtered with zZ+Unique id+zZ
* finally3.UBCG_gsi(92).codon.50.label.nwk

