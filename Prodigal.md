### Prodigal 
- it's a protein-coding gene prediction software tool for bacterial and archaeal genomes. \
Очень похоже на то, что программа на основе файла с последовательностью нуклеотидов пытается предсказать [мотив](https://ru.wikipedia.org/wiki/%D0%9C%D0%BE%D1%82%D0%B8%D0%B2_(%D0%BC%D0%BE%D0%BB%D0%B5%D0%BA%D1%83%D0%BB%D1%8F%D1%80%D0%BD%D0%B0%D1%8F_%D0%B1%D0%B8%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D1%8F)), но не факт.

**Usage** \
Вызывается через метод extract и первым работает с входными данными. \
Piper.class -> Exctractor.class -> ProdigalWrapper.class \
Аргументы: 
* `-bcg_dir`: папка, куда положить результат работы программы,
* `-i`: входной файл. \
Опционально:
* `-g`: Specify a [translation table](https://github.com/hyattpd/prodigal/wiki/Advice-by-Input-Type#alternate-genetic-codes) to use, default = 11 \
Остальные аргументы передаются дальше в hmmsearch. \
В UBCG реализован класс-обертка для вызова программы Prodigal. Внутри класса-обертки программа вызывается с аргументами:
* `-i`: Specify input file и далее указывается файл из папки /fasta 

**Output**
* `-a, --protein_file`:  Specify protein translations file path+префикс gene_pro_ + filename
* `-d, --mrna_file`:  Specify nucleotide sequences file path+префикс gene_nuc_ + filename
* `-q`: Run quietly (suppress logging output).

**FASTA format** \
[Fasta format](https://en.wikipedia.org/wiki/FASTA_format) is a text-based format for representing either nucleotide sequences or peptide sequences, in which nucleotides or amino acids are represented using single-letter codes. The format also allows for sequence names and comments to precede the sequences. 
