Here we have a specimen called `DM01`, with its fastq files `DM01_1.fastq.gz` and `DM01_2.fastq.gz` (which are called **raw data**):

```bash
$ mkdir -p /share/pool/guanliang/test/DM01
$ cd /share/pool/guanliang/test/DM01
$ ls -hrtl
-rw-rw-r-- 1 gmeng 5.6G Jun 29 00:50 DM01_2.fastq.gz
-rw-rw-r-- 1 gmeng 4.9G Jun 29 00:50 DM01_1.fastq.gz
-rw-rw-r-- 1 gmeng  416 Jun 29 01:03 all.sh
```

The raw data 
- Can be paired-end (PE) or single-end (SE)
- Generated typically by Illumina or BGISEQ
- Typically by whole genome shotgun (WGS) sequencing of total DNA, but I suppose long-range PCR + NGS data is also great.
- Target-enrichment data or transcriptome data might also work, but the success rate might not be as high as DNA data.
- **You do NOT need to trim and filter the raw data by yourself**, just provide MitoZ with them directly (you can do it of courses, but it may be just wasting your time).
    - If you want to skip the filtering step, add the `--skip_filter` option.

Have a look at the command we are going to use:

```bash
$ cat all.sh

source activate /share/pool/guanliang/soft/mitoz3.4

mitoz all  \
--outprefix DM01 \
--thread_number 16 \
--clade Chordata \
--genetic_code 2 \
--species_name "homo sapiens" \
--fq1 DM01_1.fastq.gz \
--fq2 DM01_2.fastq.gz \
--fastq_read_length 151 \
--data_size_for_mt_assembly 3 \
--assembler megahit \
--memory 50 \
--requiring_taxa Chordata
```

- Change the values of `--clade` and `--genetic_code` according to your sample.
- You can set some values for `--species_name`, or just do not set this option. This option is only used when generating a GenBank file.
- If your `DM01_1.fastq.gz` and `DM01_2.fastq.gz` are not in the current directory (i.e. `/share/pool/guanliang/test/DM01`), you need to specify the absolute paths or relative paths for them, e.g. `--fq1 /path/to/DM01_1.fastq.gz --fq2 /path/to/DM01_2.fastq.gz`.
- Set the read length of your fastq data with `--fastq_read_length`, here my read length is `151`.
- Tell MitoZ to use only 3G bp of clean data for mitogenome assembly: `--data_size_for_mt_assembly 3`. The default value is `5`.
- Here we use Megahit for assembly: `--assembler megahit`.
- And we ask Megahit to use a maximum of 50 GB RAM: `--memory 50`.
- Finally, set a required taxonomic name (e.g. order, class, family, genus) for filtering out non-target-taxon mitochondrial sequences: `--requiring_taxa Chordata`. Here, my specimen belongs to `Chordata`.


Because I used the SGE cluster to run the job, I submitted the job with:
```bash
$ qsub -cwd -l vf=50g -q small.q,medium.q,large.q -pe smp 16 -N DM01 all.sh
```
The above command will print out a JOBID, with which you can check how much RAM MitoZ is using from time to time (only if you want):
```bash
$ qstat -j JOBID
```

However, if you are going to run MitoZ locally, do:
```bash
$ nohup sh all.sh >m.log 2>m.err &
```
You can then use the `top` or `htop` (https://anaconda.org/conda-forge/htop) commands to check how much RAM MitoZ is using from time to time.

And wait for the running to finish.

_Why do we check how much RAM MitoZ is using?_ Just to make sure if your servers have enough resources for it, and to know how many specimens you can run at the same time (especially if you run MitoZ locally).


When the run finished, I got:
```bash
$ ls -lhrt
total 11G
-rw-rw-r-- 1 gmeng 5.6G Jun 29 00:50 DM01_2.fastq.gz
-rw-rw-r-- 1 gmeng 4.9G Jun 29 00:50 DM01_1.fastq.gz
-rw-rw-r-- 1 gmeng  416 Jun 29 01:03 all.sh
drwxrwxr-x 2 gmeng  282 Jun 29 02:33 clean_data
drwxrwxr-x 4 gmeng   60 Jun 29 05:49 mt_assembly
drwxrwxr-x 4 gmeng  119 Jun 29 05:54 mt_annotation
-rw-r--r-- 1 gmeng 6.5K Jun 29 06:02 all.sh.o563317
-rw-rw-r-- 1 gmeng  45K Jun 29 06:02 mitoz.log
drwxrwxr-x 4 gmeng   91 Jun 29 06:02 DM01.result
-rw-r--r-- 1 gmeng 3.3M Jun 29 06:02 all.sh.e563317
```

## 1. The raw data filtering step

The **clean_data** directory:
```bash
$ ls -lhrt clean_data/
total 20G
-rw-rw-r-- 1 gmeng gmeng 137K Jun 29 02:28 DM01.QC.json
-rw-rw-r-- 1 gmeng gmeng 483K Jun 29 02:28 DM01.QC.html
-rw-rw-r-- 1 gmeng gmeng 4.7G Jun 29 02:28 DM01.clean_R1.fq.gz
-rw-rw-r-- 1 gmeng gmeng 5.3G Jun 29 02:28 DM01.clean_R2.fq.gz
-rw-rw-r-- 1 gmeng gmeng    0 Jun 29 02:28 FastpTask.o.log
-rw-rw-r-- 1 gmeng gmeng    0 Jun 29 02:28 FastpTask.e.log
-rw-rw-r-- 1 gmeng gmeng    0 Jun 29 02:28 FastpTask.done
-rw-rw-r-- 1 gmeng gmeng 4.5G Jun 29 02:33 sampling_3.0GB.clean_R1.fq.gz
-rw-rw-r-- 1 gmeng gmeng 5.2G Jun 29 02:37 sampling_3.0GB.clean_R2.fq.gz
```

In the `all.sh` script, we provided MitoZ with the raw data files `DM01_1.fastq.gz` and `DM01_2.fastq.gz`, and MitoZ used the `fastp` program to clean them, the clean data files are `DM01.clean_R1.fq.gz` and `DM01.clean_R2.fq.gz`.

You can have a look at the filter report files `DM01.QC.json` and `DM01.QC.html` if you like.

In the `all.sh` script, we set `--data_size_for_mt_assembly 3`, so MitoZ extracted 3G bp data for us automatically from the clean data files, they are `sampling_3.0GB.clean_R1.fq.gz` and `sampling_3.0GB.clean_R2.fq.gz`, which were used for subsequent mitogenome assembly.

## 2. The mitogenome assembly step

The **mt_assembly** directory:
```bash
$ ls -lhrt mt_assembly
total 8.0K
drwxrwxr-x 3 gmeng gmeng 4.0K Jun 29 05:50 megahit
drwxrwxr-x 2 gmeng gmeng 4.0K Jun 29 05:50 DM01.megahit.result
```

In the `all.sh` script, we asked MitoZ to use Megahit to perform assembly (`--assembler megahit`), so MitoZ created a subdirectory called `megahit` here.

**Temporary files for getting the mitochondrial genomes** are in the `mt_assembly/megahit/` directory:
```bash
$ ls -lhrt mt_assembly/megahit/
total 74M
drwxrwxr-x 3 gmeng gmeng  195 Jun 29 05:37 megahit_out
-rw-rw-r-- 1 gmeng gmeng 102K Jun 29 05:40 DM01.megahit.hmmout
-rw-rw-r-- 1 gmeng gmeng 6.6K Jun 29 05:40 DM01.megahit.hmmtblout
-rw-rw-r-- 1 gmeng gmeng 5.5K Jun 29 05:40 DM01.megahit.hmmtblout.besthit
-rw-rw-r-- 1 gmeng gmeng 1.8K Jun 29 05:40 DM01.megahit.hmmtblout.besthit.sim
-rw-rw-r-- 1 gmeng gmeng 272K Jun 29 05:40 DM01.megahit.hmmtblout.besthit.sim.fa
-rw-rw-r-- 1 gmeng gmeng  20K Jun 29 05:40 DM01.megahit.hmmtblout.besthit.sim.fa.ndb
-rw-rw-r-- 1 gmeng gmeng   80 Jun 29 05:40 DM01.megahit.hmmtblout.besthit.sim.fa.nto
-rw-rw-r-- 1 gmeng gmeng  16K Jun 29 05:40 DM01.megahit.hmmtblout.besthit.sim.fa.ntf
-rw-rw-r-- 1 gmeng gmeng  236 Jun 29 05:40 DM01.megahit.hmmtblout.besthit.sim.fa.not
-rw-rw-r-- 1 gmeng gmeng  15K Jun 29 05:43 DM01.megahit.hmmtblout.besthit.sim.fa.solar.genewise.gff.cds.position.cds
-rw-rw-r-- 1 gmeng gmeng 6.7K Jun 29 05:43 DM01.megahit.hmmtblout.besthit.sim.fa.solar.genewise.gff.pep
-rw-rw-r-- 1 gmeng gmeng 2.4K Jun 29 05:43 DM01.megahit.hmmtblout.besthit.sim.fa.solar.genewise.gff.cds.position.cds.taxa
-rw-rw-r-- 1 gmeng gmeng 1.5K Jun 29 05:43 DM01.megahit.hmmtblout.besthit.sim.fa.solar.genewise.gff.cds.position.cds.taxa.sorted.uniq
-rw-rw-r-- 1 gmeng gmeng  14K Jun 29 05:43 DM01.megahit.hmmtblout.besthit.sim.fa.solar.genewise.gff.cds.position.cds.filtered
-rw-rw-r-- 1 gmeng gmeng  23K Jun 29 05:43 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fa
-rw-rw-r-- 1 gmeng gmeng  884 Jun 29 05:43 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa
-rw-rw-r-- 1 gmeng gmeng  73M Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fa.bwa.bam
-rw-rw-r-- 1 gmeng gmeng 490K Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fa.depth
-rw-rw-r-- 1 gmeng gmeng  23K Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fa.abun.fa
-rw-rw-r-- 1 gmeng gmeng   97 Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.low_abundance
-rw-rw-r-- 1 gmeng gmeng  787 Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.high_abundance_10.0X
-rw-rw-r-- 1 gmeng gmeng  548 Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.low_abundance.fasta
-rw-rw-r-- 1 gmeng gmeng  407 Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like
-rw-rw-r-- 1 gmeng gmeng  463 Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted
-rw-rw-r-- 1 gmeng gmeng  219 Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.dotted
-rw-rw-r-- 1 gmeng gmeng  388 Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.picked
-rw-rw-r-- 1 gmeng gmeng  166 Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.picked.stat
-rw-rw-r-- 1 gmeng gmeng  17K Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.picked.fa
-rw-rw-r-- 1 gmeng gmeng 5.9K Jun 29 05:50 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.Not-picked.fa
-rw-rw-r-- 1 gmeng gmeng   75 Jun 29 05:50 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.Not-picked
-rw-rw-r-- 1 gmeng gmeng  17K Jun 29 05:50 DM01.megahit.mitogenome.fa
-rw-rw-r-- 1 gmeng gmeng  191 Jun 29 05:50 DM01.megahit.overlap_information
-rw-rw-r-- 1 gmeng gmeng  17K Jun 29 05:50 DM01.megahit.start2end_for-circular-mt-only
```

In this directory, **somes of the most useful files could be `mt_assembly/megahit/DM01.megahit.hmmtblout.besthit.sim` and `mt_assembly/megahit/DM01.megahit.hmmtblout.besthit.sim.fa`, which are the initial resulting files output by HMMER, and can be used for checking cross-contamination in your big projects**. See https://github.com/linzhi2013/MitoZ/wiki/Some-important-intermediate-files.

Meanwhile, **MitoZ collected the import resulting files to the `DM01.megahit.result` directory**. Have a look at it:
```bash
$ ls -lhrt mt_assembly/DM01.megahit.result/
total 64K
-rw-rw-r-- 1 gmeng gmeng   97 Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.low_abundance
-rw-rw-r-- 1 gmeng gmeng  548 Jun 29 05:49 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.low_abundance.fasta
-rw-rw-r-- 1 gmeng gmeng   75 Jun 29 05:50 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.Not-picked
-rw-rw-r-- 1 gmeng gmeng 5.9K Jun 29 05:50 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.Not-picked.fa
-rw-rw-r-- 1 gmeng gmeng  17K Jun 29 05:50 DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.picked.fa
-rw-rw-r-- 1 gmeng gmeng  17K Jun 29 05:50 DM01.megahit.mitogenome.fa
-rw-rw-r-- 1 gmeng gmeng  191 Jun 29 05:50 DM01.megahit.overlap_information
```

MitoZ uses the HMMER program to fish out the candidate mitochondrial sequences, and then further filter them by the taxonomic assignment, sequences belonging to non-target-taxon are discarded (`--requiring_taxa Chordata`). Next, MitoZ separates the remained sequences by the abundance information, **low-coverage sequences are output to `DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.low_abundance` and `DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.low_abundance.fasta`, in case the users want to search for some missing genes from them.**

```bash
$ cat mt_assembly/DM01.megahit.result/DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.low_abundance
k141_626356	COX3	658	784	506	378	506	-	abun=1.0000
k141_626356	ND3	1	307	308	1	506	-	abun=1.0000
```

For the high-coverage sequences, MitoZ further picks the sequences based on the completeness of protein-coding genes (PCGs). So we got the files `DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.picked.fa` vs.  `DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.Not-picked` and `DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.Not-picked.fa`.

```bash
$ cat mt_assembly/DM01.megahit.result/DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.Not-picked
>k141_402622 abun=10.9365 length=5830 score=3.835
ND5	3319	3805	20	588	+	4
```
Although this sequence (`k141_402622`) has high coverage of `10.9365`, but there better sequences:
```bash
$ cat  mt_assembly/megahit/DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.picked
>k141_250555 abun=1110.0000 length=16594 score=19535.356
ND3	1	309	1	308	-	4
COX3	379	1163	1	784	-	4
ATP6	1163	1846	1	683	-	4
ATP8	1837	2004	1	160	-	4
COX2	2086	2769	1	683	-	4
COX1	2927	4482	1	1542	-	4
ND2	4885	5928	1	1034	-	4
ND1	6139	7113	11	971	-	4
CYTB	10887	12027	1	1138	-	4
ND6	12099	12620	1	509	+	4
ND5	12615	14454	12	1828	-	4
ND4	14674	16054	1	1370	-	4
ND4L	16048	16344	2	297	-	4
```
The digit `4` of the last column indicates this gene is complete compared to a defined length for the gene (For me, the definition file is `/share/pool/guanliang/soft/mitoz3.4/lib/python3.8/site-packages/mitoz/profiles/CDS_HMM/Chordata_CDS_length_list`)

Finally, MitoZ checks if the picked mitogenome (`DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.picked.fa`) is complete:
```bash
$ grep '>' mt_assembly/DM01.megahit.result/DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fasta-like.sorted.picked.fa
>k141_250555 abun=1110.0000 length=16594 score=19535.356
```

If there are overlapping between the 5'-end and 3'-end of the sequence, MitoZ will remove the overlapping region, generating two final resulting files for the assembly step:
```bash
$ ls -lhrt  mt_assembly/DM01.megahit.result/DM01.megahit.overlap_information mt_assembly/DM01.megahit.result/DM01.megahit.mitogenome.fa
-rw-rw-r-- 1 gmeng 17K Jun 29 05:50 mt_assembly/DM01.megahit.result/DM01.megahit.mitogenome.fa
-rw-rw-r-- 1 gmeng 191 Jun 29 05:50 mt_assembly/DM01.megahit.result/DM01.megahit.overlap_information
```
**The `DM01.megahit.mitogenome.fa` file is the mitochondrial genome file, which will be used for subsequent analysis**.
```bash
$ grep '>' mt_assembly/DM01.megahit.result/DM01.megahit.mitogenome.fa
>k141_250555 topology=circular
```

**The `DM01.megahit.overlap_information` shows the overlapping information**:
```bash
$ cat mt_assembly/DM01.megahit.result/DM01.megahit.overlap_information
>k141_250555 overlap between 5' and 3' are 142bp
AAGCCCGAGGGTTAGAAGTACTAGAATAGCTGATGCTCAAAAGAATGTTGTTACAGGAGAAGGGAGTTGGTCTCCTCAAGGGAGAGGAAGTAATAAGGCAATTTCTAGGTCAAACAAGAGAAATAGGATCGCAACTAGGAA
```

Because the overlapping region is quite long (`142bp`), and the sequence content is not simple repeats, we have high confidence in saying the mitogenome is complete. See also https://github.com/linzhi2013/MitoZ/wiki/Known-issues#1-circularity-problem-and-its-solution and https://github.com/linzhi2013/MitoZ/wiki/Known-issues#2-simple-repeats-found-in-the-overlapping-region.

Besides, you can have a look at the sequencing depth along with the sequences:
```bash
$ head mt_assembly/megahit/DM01.megahit.hmmtblout.besthit.sim.filtered-by-taxa.fa.depth
k141_402622	1	38
k141_402622	2	38
k141_402622	3	38
k141_402622	4	39
k141_402622	5	39
k141_402622	6	40
k141_402622	7	40
k141_402622	8	40
k141_402622	9	40
k141_402622	10	40
```
The header's meaning: `seqid position_of_the_sequence coverage`.

If there are some very high or very low coverage, which may indicate there are Ns or repeats and need further check. The completeness will be further verified in the final visualization step, from the SVG/PNG files you can see the coverage distribution clearly (see later section). 


## 3. The annotation step

The **mt_annotation** directory:
```bash
$ ls -hlrt mt_annotation/
total 8.0K
drwxrwxr-x 3 gmeng gmeng 4.0K Jun 29 05:54 tmp_DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa
drwxrwxr-x 2 gmeng gmeng 4.0K Jun 29 06:02 DM01.DM01.megahit.mitogenome.fa.result
```

Let's have a look at the `mt_annotation/tmp_DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa` first:
```bash
$ ls -lhrt mt_annotation/tmp_DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa
total 404K
-rw-rw-r-- 1 gmeng  17K Jun 29 05:50 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa
-rw-rw-r-- 1 gmeng   20 Jun 29 05:50 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.not
-rw-rw-r-- 1 gmeng  20K Jun 29 05:50 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.ndb
-rw-rw-r-- 1 gmeng    8 Jun 29 05:50 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.nto
-rw-rw-r-- 1 gmeng  16K Jun 29 05:50 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.ntf
-rw-rw-r-- 1 gmeng  13K Jun 29 05:51 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.solar.genewise.gff.cds.position.cds
-rw-rw-r-- 1 gmeng 5.4K Jun 29 05:51 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.solar.genewise.gff.pep
-rw-rw-r-- 1 gmeng  503 Jun 29 05:51 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.cds.position
-rw-rw-r-- 1 gmeng 1.5K Jun 29 05:51 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.solar.genewise.gff.cds.position.cds.taxa
-rw-rw-r-- 1 gmeng   29 Jun 29 05:51 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.most_related_species.txt
-rw-rw-r-- 1 gmeng  503 Jun 29 05:51 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.cds.position.sorted
-rw-rw-r-- 1 gmeng  388 Jun 29 05:51 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.cds.position.sorted.revised
-rw-rw-r-- 1 gmeng  378 Jun 29 05:51 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.cds.position.sorted.revised.filtered
-rw-rw-r-- 1 gmeng 1.5K Jun 29 05:51 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.cds.ft
-rw-rw-r-- 1 gmeng 1.4K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.trna
-rw-rw-r-- 1 gmeng 1.6K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.trna.ft
-rw-rw-r-- 1 gmeng 1.4K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.s-rRNA.tbl
-rw-rw-r-- 1 gmeng  11K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.s-rRNA.out
-rw-rw-r-- 1 gmeng   95 Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.s-rRNA.ft
-rw-rw-r-- 1 gmeng 1.5K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.l-rRNA.tbl
-rw-rw-r-- 1 gmeng  17K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.l-rRNA.out
-rw-rw-r-- 1 gmeng   95 Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.l-rRNA.ft
-rw-rw-r-- 1 gmeng   77 Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.control_region.ft
-rw-rw-r-- 1 gmeng 3.2K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.tbl
-rw-rw-r-- 1 gmeng  17K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.fsa
-rw-rw-r-- 1 gmeng  79K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.sqn
-rw-rw-r-- 1 gmeng  36K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.gbf
-rw-rw-r-- 1 gmeng  494 Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.val
-rw-rw-r-- 1 gmeng   79 Jun 29 05:54 errorsummary.val
-rw-rw-r-- 1 gmeng 4.9K Jun 29 05:54 summary.txt
-rw-rw-r-- 1 gmeng  17K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.gbf.gene.fasta
-rw-rw-r-- 1 gmeng  12K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.gbf.cds.fasta
-rw-rw-r-- 1 gmeng 2.6K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.gbf.trna.fasta
-rw-rw-r-- 1 gmeng 2.7K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.gbf.rrna.fasta
-rw-rw-r-- 1 gmeng  17K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.gbf.fasta
-rw-rw-r-- 1 gmeng 4.3K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.gbf.cds_translation.fasta
drwxrwxr-x 2 gmeng 4.0K Jun 29 06:02 mt_visualization
```

## 4. The visualization step

In the sub-sub-sub directory called **mt_visualization**:
```bash
$ ls -lhrt mt_annotation/tmp_DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa/mt_visualization/
total 27M
-rw-rw-r-- 1 gmeng  36K Jun 29 05:54 DM01_DM01.megahit.mitogenome.fa_mitoscaf.fa.gbf.sortedByLength
-rw-rw-r-- 1 gmeng 1.2K Jun 29 05:54 visual_config.txt
-rw-rw-r-- 1 gmeng 1.4K Jun 29 05:54 circos.map.sh
-rw-rw-r-- 1 gmeng   34 Jun 29 05:54 circos.strand.text.txt
-rw-rw-r-- 1 gmeng  17K Jun 29 05:54 circos.mito.fa
-rw-rw-r-- 1 gmeng   36 Jun 29 05:54 circos.karyotype.txt
-rw-rw-r-- 1 gmeng  828 Jun 29 05:54 circos.gene.text.txt
-rw-rw-r-- 1 gmeng 5.4K Jun 29 05:54 circos.features.txt
-rw-rw-r-- 1 gmeng  13M Jun 29 06:02 circos.bam
-rw-rw-r-- 1 gmeng 8.3M Jun 29 06:02 circos.sorted.bam
-rw-rw-r-- 1 gmeng 231K Jun 29 06:02 circos.dep
-rw-rw-r-- 1 gmeng 316K Jun 29 06:02 circos.depth.txt
-rw-rw-r-- 1 gmeng 3.7K Jun 29 06:02 circos.conf
-rw-rw-r-- 1 gmeng 342K Jun 29 06:02 circos.png
-rw-rw-r-- 1 gmeng 4.9M Jun 29 06:02 circos.svg
```


## 5. The final resulting files
```bash
$ ls -lhrt DM01.result/
total 8.0K
drwxrwxr-x 2 gmeng gmeng 4.0K Jun 29 06:02 DM01.megahit.result
drwxrwxr-x 2 gmeng gmeng 4.0K Jun 29 06:02 DM01.DM01.megahit.mitogenome.fa.result
```


To do.
