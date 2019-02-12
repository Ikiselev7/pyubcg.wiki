**Align step**

[Here](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.xml#R7VpLc6M4EP41rpo5xAUIsH1M7Ez2kNRmk9qayVEDArQrI5eQY3t%2B%2FbZAmIdsh2RN8FZtcjBqvVtff91qGKH5cnsn8Cp54CFhI8cKtyO0GDmOjbwZ%2FCjJrpBMbLcQxIKGulEleKa%2FiBZaWrqmIckaDSXnTNJVUxjwNCWBbMiwEHzTbBZx1px1hWNiCJ4DzEzpdxrKpJBOnUkl%2F43QOClntn294SUuG%2BudZAkO%2BaYmQrcjNBecy%2BJpuZ0TppRX6qXo9%2B1I7X5hgqSyS4eNE%2F3xu3v7cj%2BLlov7p1%2FrO8u6sn29OLkrd0xCUIAuciETHvMUs9tKeiP4Og2JGtaCUiKXDB5teISViN0PLc8LL6ow9sriYluvXOx06S8i5U6fPV5LDqJq5nvOV3r8Yq1qgUd1oEUZX4uAnNq4xhIWMZEn2jn7kwKIE74ksG7oJwjDkr4214E11uJ9u%2Bo44EGfyHtOpxj3FbO1nmn8M4gVjCkDozBOjjEwC3VCm4RK8rzCuQo2YJnNc9LDEiHJ9rQmzZ3rDiWqd83iprIRu5QlNftwrZ5UVRrkmYC8pfJHBV0ovdRqKhSrwoAgdjqC2LYOn%2BXnoNgxUPxIV0SMA4YzE8TVmdifAmR74jSQbHvdkOz1hmTL0MkZkGzXcFyh%2BjCS%2F0M07nW0gMmQBuAZBvAE41LyStOczHEm8Rcg9q8Vs8NEPoMN3fwU8BSrJ5qu1vIRiwx6fflq1g%2FqDmy%2F5Q%2B8Aw7BdU0z8vsyI2SbCvnfjE6ZR5doyBvSjiaGHV0zGqeFFREcJPDz58387qD5YNW0k918tgdCaPK27RxyQb3ZzsxQdMRFpeNcleqKA7c9%2BLlS1zsaRSTfMOxc8IBk2YEAFXQkm%2BrLpOB%2FkzlnML5qgvz8D2qACFlNHnnqvzxHkAUwGYHKG6V7Che2a12xpGHIjrFe08AjnsraHMXfmQ61FSD7ZlgBd2HzTJ2%2BztTtJay48AC5zCK8SWxoNiSxlctsM9vFBskzZ9wxTO6NoxzzWmECPA2vVQ4ISilPybFkxdjZu%2BSXeuUR%2F%2FyRWGAITB%2BBdO3EvBP3ms7I1zM8cpqzv0aMO2ny36yFg2KbulM9a9Uax2vxaDuBUGjBGCeH1H7T%2FyKKnJ6VNSvINRBnvYG4IVILqCtzDnq1KpdZY4EHHEXyO7Dg5eQYXNQEMXIHTzK472LPXI00OBYDTK1pPQoYW3kUdeJmBIVHIijsRYVw52bIzrcZNChDtlOobWrrSpFtqrXbXNs3Rw6esBqCH7tmnpzpoPxo5p4CngZYkhRmLxJJA6aNPKudNuocWHpeXyqbGipTSbkFYURSng6sMd9HF6cxZIbi3ygDai8yMzFeXQHoJKY6VbPiGVWqPJznjMquBzT92Y7b8S%2FNcSP%2FnI7b6X57%2F2jsOoBfL%2FA4lF9vY8azP%2BjXkd26%2BrTv0n37dTPfulyrLy8YybMTFxpc7%2BOqwWzU7eXVw4Wn2tCso3UO%2BgoBmantJ4LDwi81vq049gbugcD%2BLu%2F9W%2Fst9mTSzQjc2bs1DcXqq6WCbKpvv9DtPw%3D%3D) is the scheme of align step.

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

