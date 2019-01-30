**Original Hmmsearch database** is UniProtKB/Swiss-Prot FASTA format flatfile:
The UniProt Knowledgebase ([UniProtKB](https://www.uniprot.org/help/uniprotkb)) is the central hub for the collection of functional information on proteins, with accurate, consistent and rich annotation. In addition to capturing the core data mandatory for each UniProtKB entry (mainly, the amino acid sequence, protein name or description, taxonomic data and citation information), as much annotation information as possible is added. This includes widely accepted biological ontologies, classifications and cross-references, and clear indications of the quality of annotation in the form of evidence attribution of experimental and computational data.
The UniProt Knowledgebase consists of two sections: a section containing manually-annotated records with information extracted from literature and curator-evaluated computational analysis, and a section with computationally analyzed records that await full manual annotation. For the sake of continuity and name recognition, the two sections are referred to as "UniProtKB/Swiss-Prot" (reviewed, manually annotated) and "UniProtKB/TrEMBL" (unreviewed, automatically annotated), respectively.

Есть еще UniProtKB/TrEMBL - насколько понимаю, отличается только тем, что “содержит записи, проанализированные с помощью компьютерной техники, которые дополнены при помощи автоматической аннотации” - Unreviewed , также содержит нужные данные и имеет больший размер.

Туториал hmm использует в качестве примера  globins45.fa:

![globins45.fa](https://github.com/Ikiselev7/pyubcg/blob/master/image/globins45_fa.jpg)

- name of each target and sequence.

***

Идея - использовать [базу](https://www.uniprot.org/uniprot/?query=reviewed:yes) - можно настроить какие столбцы нужны - выбрать Entry name (или Gene names ?) и Length, но скачиваются все данные.

**Определить**
- содержит ли нужные организмы (только прокариоты\эукариоты):
не при помощи domain - понять как отделить эукариот и прокариот

![](https://github.com/Ikiselev7/pyubcg/blob/master/image/organism.jpg)

- Посмотреть по нужному таксону  - superkindom

![](https://github.com/Ikiselev7/pyubcg/blob/master/image/taxon.jpg)

- Убрать лишние столбцы - посмотреть как серч работает.

***

**Как hmmsearch работает с базой:**

![](https://github.com/Ikiselev7/pyubcg/blob/master/image/hmmsearch_with_db/hmm_with_db.jpg)

![](https://github.com/Ikiselev7/pyubcg/blob/master/image/hmmsearch_with_db/hmm_with_db_2.jpg) 

![](https://github.com/Ikiselev7/pyubcg/blob/master/image/hmmsearch_with_db/hmm_with_db_3.jpg)

![](https://github.com/Ikiselev7/pyubcg/blob/master/image/hmmsearch_with_db/hmm_with_db_4.jpg)

![](https://github.com/Ikiselev7/pyubcg/blob/master/image/hmmsearch_with_db/hmm_with_db_5.jpg)

![](https://github.com/Ikiselev7/pyubcg/blob/master/image/hmmsearch_with_db/hmm_with_db_6.jpg)

![](https://github.com/Ikiselev7/pyubcg/blob/master/image/hmmsearch_with_db/hmm_with_db_7.jpg)

Вроде как везде заточено под содержание имя-последовательность.