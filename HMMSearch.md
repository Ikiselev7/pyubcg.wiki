### Hmmsearch
- search profile(s) against a sequence database

**Synopsis** \
hmmsearch [options]hmmfile seqdb

**Description** \
hmmsearch is used to search one or more profiles against a sequence database. For each profile in hmmfile, use that query profile to search the target database of sequences in seqdb, and output ranked lists of the sequences with the most significant matches to the profile. \
Either the query hmmfile or the target seqdb may be ’-’ (a dash character), in which case the query profile or target database input will be read from a stdin pipe instead of from a file. Only one input source can come through stdin, not both. An exception is that if the hmmfile contains more than one profile query, then seqdb cannot come from stdin, because we can’t rewind the streaming target database to search it with another profile.\
HMMER User's guide is [here](http://eddylab.org/software/hmmer/Userguide.pdf).

**Usage**\
Piper.class -> Exctractor.class -> HmmsearchWrapper.class \
In Piper.class  are set argHmmsearch:
* `hmmsearchPath` - path to Hmmsearch
* `-h - Help`; print a brief reminder of command line usage and all available options
* hmmProfileFile -  File with profiles in it, to use eagh of them to search the target database of sequences
* `seqdb` - database, file containing protein sequences - must be in hmmpgmd format - when installed inside a wrapper hmmsearch, it sets like String CdsProFileName
* `-E` - In the per-target output, report target sequences with an E-value of `<=<x>`. The default is 10. 0, meaning that on average, about 10 false positives will be reported per query, so you can see the top of the noise and decide for yourself if it’s really noise.
* `--noali` - Omit the alignment section from the main output. This can greatly reduce the output volume
* `--cut _ tc` - Use the TC (trusted cutoff) bit score thresholds in the model to set per-sequence (TC1) and per-domain (TC2) reporting and inclusion thresholds. TC thresholds are generally consid-ered to be the score of the lowest-scoring known true positivethat is above all known false positives
* `--cpu - <n>` Set the number of parallel worker threads to `<n>`. On multicore machines, the default is 2. You can also control this number by setting an environment variable, `HMMER_NCPU`. There is also a master thread, so the actual number of threads that HMMER spawns is `<n>`+1. This option is not available if HMMER was compiled with POSIX threads support turned off. As `n` is used `Integer.toString(threads)` \
There are much more parameters, but only these are used. More information about parameters is  [here](http://eddylab.org/software/hmmer/Userguide.pdf), if you need to supplement them.

**Use a  FASTA format flatfile** \
hmmsearch accepts any FASTA file as target database input. It also accepts EMBL/UniProtKB text format, and Genbank format. It will automatically determine what format your file is in.

**Output** \
The output format is designed to be human-readable, but is often so voluminous that reading it is impractical, and parsing it is a pain. The `--tblout` and `--domtblout` options save output in simple tabular formats that are concise and easier to parse. The `-o` option allows redirecting the main output, including throwing it away in /dev/null. \
Options for Controlling Output:
* `-o <f> ` Direct the main human-readable output to a file <f>instead of the default stdout.
* `-A <f>` Save a multiple alignment of all significant hits (those satisfying inclusion thresholds) to the file <f>.
* `--tblout <f>`  Save a simple tabular (space-delimited) file summarizing the per-target output, with one data line per homologous target sequence found.
* `--domtblout <f> ` Save a simple tabular (space-delimited) file summarizing the per-domain output, with one data line per homologous domain detected in a query sequence for each homologous model. 
* `-acc` Use accessions instead of names in the main output, where available for profiles and/or sequences. hmmer user’s guide  99
* `--noali` Omit the alignment section from the main output. This can greatly reduce the output volume.
* `--notextw` Unlimit the length of each line in the main output. The default is a limit of 120 characters per line, which helps in displaying the output cleanly on terminals and in editors, but can truncate target profile description lines.
* `--textw <n>`  Set the main output’s line length limit to <n> characters per line. The default is 120 

_Example:_ \
`% hmmsearch globins4.hmm globins.fa` \
This will print an output of the search results, with a table of significant hits followed by their alignments. \
`% hmmsearch globins4.hmm uniprot_sprot.fasta > globins4.out` \
Output: globins4.out 

The first section is the header that tells you what program you ran, on what, and with what options: \
![](https://github.com/Ikiselev7/pyubcg/blob/master/image/first_section.jpg) 

The second section is the sequence top hits list. It is a list of ranked top hits (sorted by E-value, most significant hit first), formatted in a BLAST-like style \
![](https://github.com/Ikiselev7/pyubcg/blob/master/image/second_section.jpg)

The last two columns are the name of each target sequence and optional description. The description line usually gets truncated just to keep line lengths down to something reasonable.\
The most important number here is the first one, the sequence E-value. The E-value is the expected number of false positives (nonhomologous sequences) that scored this well or better. The E-value is a measure of statistical significance. The lower the E-value, the more significant the hit. The E-value is based on the sequence bit score, the second number.This is the log-odds score for the complete sequence. Some people like to see a bit score instead of an E-value, because the bit score doesn’t depend on the size of the sequence database, only on the profile and the target sequence. The E-value does depend on the size of the database you search: if you search a database ten times larger, you get ten times the number of false positives. \
The next number, the bias, is a correction term for biased sequence composition that was applied to the sequence bit score. The only time you really need to pay attention to the bias value is when it’s large, on the same order of magnitude as the sequence bit score. Sometimes (rarely) the bias correction isn’t aggressive enough, and allows a non-homolog to retain too much score. Conversely, the bias correction can be too aggressive sometimes, causing you to miss homologs. You can turn the biased-composition score correction off. \
The next three numbers are again an E-value, score, and bias, but only for the single best-scoring domain in the sequence, rather than the sum of all its identified domains. The rationale for this isn’t apparent in the globin example, because all the globins in this example consist of only a single globin domain. 

***

Source code - [hmmsearch.с](https://drive.google.com/file/d/1yakpmaKz-Ws5AcVZ1wmasUotqq6WloGG/view)\
There is man and guide in [documentation](http://hmmer.org/documentation.html)
