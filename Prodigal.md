### Prodigal 
- it's a protein-coding gene prediction software tool for bacterial and archaeal genomes. \
Looks like the program tries to predict [motive](https://ru.wikipedia.org/wiki/%D0%9C%D0%BE%D1%82%D0%B8%D0%B2_(%D0%BC%D0%BE%D0%BB%D0%B5%D0%BA%D1%83%D0%BB%D1%8F%D1%80%D0%BD%D0%B0%D1%8F_%D0%B1%D0%B8%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D1%8F))  based on a nucleotide sequence file, but it's not a fact.

**Usage** \
Called via the extract method and works first with input. \
Piper.class -> Exctractor.class -> ProdigalWrapper.class \
Arguments: 
* `-bcg_dir`: the folder, where program result will lie.
* `-i`: input file. \
Optional:
* `-g`: Specify a [translation table](https://github.com/hyattpd/prodigal/wiki/Advice-by-Input-Type#alternate-genetic-codes) to use, default = 11 \
Other arguments passed on to hmmsearch. \
In UBCG a wrapper class realized for calling the Prodigal program. Inside the wrapper class, the program is called with arguments:
* `-i`: Specify input file and then file specified from folder /fasta 

_Output_
* `-a, --protein_file`:  Specify protein translations file path+prefix gene_pro_ + filename
* `-d, --mrna_file`:  Specify nucleotide sequences file path+prefix gene_nuc_ + filename
* `-q`: Run quietly (suppress logging output).

**FASTA format** \
[Fasta format](https://en.wikipedia.org/wiki/FASTA_format) is a text-based format for representing either nucleotide sequences or peptide sequences, in which nucleotides or amino acids are represented using single-letter codes. The format also allows for sequence names and comments to precede the sequences. 

**Output** \
By default, Prodigal produces one output file, which consists of gene coordinates and some metadata associated with each gene. However, the program can produce four more output files at the user's request: protein translations (with the -a option), nucleotide sequences (with the -d option), a complete listing of all start/stop pairs along with score information (with the -s option), and a summary of statistical information about the genome or metagenome (with the -w option). Below, we explain the output of each of these types of files. \
`-a, --protein_file` \
The protein translation file consists of all the proteins from all the sequences in multiple FASTA format. The FASTA header begins with a text id consisting of the first word of the original FASTA sequence header followed by an underscore followed by the ordinal ID of the protein. This text id is not guaranteed to be unique (it depends on the FASTA headers supplied by the user), which is why we recommend using the "ID" field in the final semicolon-delimited string instead. \
An example header for the 4th protein in the E. coli genome with id NC_000913: \
`>NC_000913_4 # 3734 # 5020 # 1 # ID=1_4;partial=00;start_type=ATG;rbs_motif=GGA/GAG/AGG;rbs_spacer=5-10bp;g
c_cont=0.528` \
The next three fields in the header, delimited by "#" signs, are the leftmost coordinate in the genome, the rightmost coordinate, and the strand (1 for forward strand genes, -1 for reverse strand genes). Following the coordinate information is a semicolon-delimited string identical to the one described in the gene coordinates file (see the list there for field definitions), using only the following fields: ID, partial, start_type, stop_type, rbs_motif, rbs_spacer, gc_cont, and gc_skew, and conf. The header does not contain any of the scoring information about that gene except for the conf field. \
`-d, --mrma_file` \
The nucleotide sequence file produces multiple FASTA output following the same rules and conventions as described in the Protein Translations section. The only additional point worth noting is that Prodigal uses the DNA alphabet to produce these sequences, not mRNA (so you will see 'T' in the output and not 'U'). \
Other possible formats:
* gbk:  Genbank-like format (Default
* gff:  GFF forma
* sqn:  Sequin feature table format
* sco:  Simple coordinate output

***

Source code is [here](https://github.com/hyattpd/Prodigal) \
**Note** Programmer’s comment to one issue:
> Prodigal 3 is very much a work in progress; I wouldn't advise anyone to be using it for anything. I was in the middle of the regular gene prediction part (it's still unfinished), and the metagenome part has been disabled (since it has to be totally redone for the new training file scheme).





