Here we have a specimen called `DM01`, with its fastq files `DM01_1.fastq.gz` and `DM01_2.fastq.gz`:

```bash
$ mkdir -p /share/pool/guanliang/test/DM01
$ cd /share/pool/guanliang/test/DM01
$ ls -hrtl

```

Have a look at the command we are going to use:

```bash
$ cat all.sh

source activate /share/pool/guanliang/soft/mitoz3.4

mitoz all  \
--outprefix DM01 \
--thread_number 16 \
--clade Chordata \
--genetic_code 2 \
--species_name "Oryzias setnai" \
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

However, if you are going to run it locally, do:
```bash
$ nohup sh all.sh >m.log 2>m.err &
```
And wait for the running to finish.

When the run finished, I got:
```bash
$
```
