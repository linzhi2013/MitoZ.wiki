# Fragmented results or few genes recovered

Try the multiple kmer strategies (via the `--assembler` option):
1. try different kmers for MitoAssemble.
2. try Megahit assembler
3. try the SPAdes assembler
4. use more data (also check the `--data_size_for_mt_assembly` option)

See https://github.com/linzhi2013/MitoZ/wiki/New-Features#2-two-new-assemblers.

#  How good are my results?

There are several aspects you should consider:

**1. The sequencing depth along the mitochondrial sequence(s)**

   Check the `circos.png` or `circos.svg` files, and `circos.depth.txt` for the exact coverage of each site.

**2. Internal stop codons within PCGs**

   Could be due to:

 - Ns in the sequences. 

If the region around the internal stop codons has high sequencing coverage, 
 - please check if you are using the correct genetic code (`--genetic_code`)
 - could be Numts?
 - could be contaminants (i.e. belonging to other clades instead of your target species)

**3. The circularity of your mitochondrial sequence**

- Check the `summary.txt` file
- check the `*.overlap_information` file. How long is the overlapping region? Is the overlapping region a simple repeat (e.g. 'AAAAAA', which is not reliable as an indicator of circularity)?

    If you are using your own mitogenome file, make sure the sequence header line has `topology=circular` or `topology=linear`.

**4. Is there any gene missing?**

   Sometimes, even when the result mitogenome is complete ('circular'), due to the limitation of the annotation program, e.g., MiTFi for tRNA, some tRNA genes can still be missing.

   See also https://github.com/linzhi2013/MitoZ/wiki/Extending-MitoZ's-database.

**5. Can my result sequences be contaminations or NUMTs?**

   Blast your result sequences again NCBI NT database.

