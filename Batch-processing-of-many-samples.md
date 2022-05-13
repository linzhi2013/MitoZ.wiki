Say, you have raw data files that look like this:
```bash
$ ls /abspath/to/fastq/sampleID.*.fq.gz

/abspath/to/fastq/sampleID_1.1.fq.gz
/abspath/to/fastq/sampleID_1.2.fq.gz
/abspath/to/fastq/sampleID_2.1.fq.gz
/abspath/to/fastq/sampleID_2.2.fq.gz
/abspath/to/fastq/sampleID_3.1.fq.gz
/abspath/to/fastq/sampleID_3.2.fq.gz
```
then you can do:

```bash
$ mkdir -p /my/workdir/projectID
$ cd /my/workdir/projectID

$ ls /abspath/to/fastq/sampleID.*.fq.gz | awk 'NR%2{printf "%s ",$0;next;}1' > sample_fq.list

$ cat sample_fq.list
/abspath/to/fastq/sampleID_1.1.fq.gz /abspath/to/fastq/sampleID_1.2.fq.gz
/abspath/to/fastq/sampleID_2.1.fq.gz /abspath/to/fastq/sampleID_2.2.fq.gz
/abspath/to/fastq/sampleID_3.1.fq.gz /abspath/to/fastq/sampleID_3.2.fq.gz

$ cat sample_fq.list | perl -ne '
chomp; 
my @a=split /\s+/; 
my $b=(split /\//, $a[0])[-1]; 
my $sample=(split /\./, $b)[0]; 

mkdir $sample; 
chdir $sample;

`echo "mitoz all --fq1 $a[0] --fq2 $a[1] --outprefix $sample --thread_number 8 --clade Chordata --genetic_code 2 --insert_size 250 --fastq_read_length 150 --assembler mitoassemble --kmers 51, 71, 91 --requiring_taxa Chordata" > mitoz.sh`;

`qsub -cwd -l vf=100g -q all.q -pe smp 8 mitoz.sh` ; 

chdir "../" ; '

```

## About the `qsub` command
You can make your jobs run on specific nodes, or exclude some nodes.

```bash
# to run on only these nodes
qsub -cwd -l vf=100g -l h='(node1|node2|node3)' -q all.q -pe smp 8 mitoz.sh
# or exclude these nodes
qsub -cwd -l vf=100g -l h='!(node1|node2|node3)' -q all.q -pe smp 8 mitoz.sh
```

