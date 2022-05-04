```bash
$ mitoz assemble -h
usage: mitoz assemble [-h] [--workdir <STR>] --outprefix <STR>
                      [--thread_number <INT>] --fq1 <file> [--fq2 <file>]
                      [--insert_size <INT>] [--fastq_read_length <INT>]
                      [--assembler <STR>] [--kmers <INT> [<INT> ...]]
                      [--profiles_dir <STR>] [--filter_by_taxa]
                      [--requiring_taxa <STR>]
                      [--requiring_relax {0,1,2,3,4,5,6}]
                      [--min_abundance <float>] [--abundance_pattern <STR>]
                      [--genetic_code <INT>]
                      [--clade {Chordata,Arthropoda,Echinodermata,Annelida-segmented-worms,Bryozoa,Mollusca,Nematoda,Nemertea-ribbon-worms,Porifera-sponges}]

Mitochondrial genome assembly from input fastq files.

optional arguments:
  -h, --help            show this help message and exit

Common arguments:
  --workdir <STR>       workdir [./]
  --outprefix <STR>     output prefix
  --thread_number <INT>
                        thread number [8]

Input fastq files:
  --fq1 <file>          fastq 1 file. Set only this option but not --fastq2
                        means SE data. [required]
  --fq2 <file>          fastq 2 file (optional)
  --insert_size <INT>   insert size of input fastq files [250]
  --fastq_read_length <INT>
                        read length of fastq reads, used by mitoAssemble.
                        [150]

Assembly arguments:
  --assembler <STR>     Assembler to be used. [mitoassemble]
  --kmers <INT> [<INT> ...]
                        kmer size(s) to be used. Multiple kmers can be used,
                        separated by space [71]

Search mitochondrial sequences arguments:
  --profiles_dir <STR>  Directory cotaining 'CDS_HMM/', 'MT_database/' and
                        'rRNA_CM/'. [/home/gmeng/.conda/envs/mybase/envs/mitoz
                        _3.0/lib/python3.6/site-packages/mitoz/profiles]
  --filter_by_taxa      filter out non-requiring_taxa sequences by mito-PCGs
                        annotation to do taxa assignment.[True]
  --requiring_taxa <STR>
                        filtering out non-requiring taxa sequences which may
                        be contamination [Arthropoda]
  --requiring_relax {0,1,2,3,4,5,6}
                        The relaxing threshold for filtering non-target-
                        requiring_taxa. The larger digital means more
                        relaxing. [0]
  --min_abundance <float>
                        the minimum abundance of sequence required. Set this
                        to any value <= 0 if you do NOT want to filter
                        sequences by abundance [10]
  --abundance_pattern <STR>
                        the regular expression pattern to capture the
                        abundance information in the header of sequence
                        ['abun\=([0-9]+\.*[0-9]*)']
  --genetic_code <INT>  which genetic code table to use? 'auto' means
                        determined by '--clade' option. [auto]
  --clade {Chordata,Arthropoda,Echinodermata,Annelida-segmented-worms,Bryozoa,Mollusca,Nematoda,Nemertea-ribbon-worms,Porifera-sponges}
                        which clade does your species belong to? [Arthropoda]
```