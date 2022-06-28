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
