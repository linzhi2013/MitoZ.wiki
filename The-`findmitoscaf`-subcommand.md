
```bash
$ mitoz findmitoscaf -h
usage: mitoz findmitoscaf [-h] --fastafile <file> [--fq1 <file>]
                          [--fq2 <file>] --outprefix <STR> [--workdir <STR>]
                          [--thread_number <INT>] [--profiles_dir <STR>]
                          [--filter_by_taxa] [--requiring_taxa <STR>]
                          [--requiring_relax {0,1,2,3,4,5,6}]
                          [--min_abundance <float>]
                          [--abundance_pattern <STR>] [--genetic_code <INT>]
                          [--clade {Chordata,Arthropoda,Echinodermata,Annelida-segmented-worms,Bryozoa,Mollusca,Nematoda,Nemertea-ribbon-worms,Porifera-sponges}]

Search for mitochondrial sequences from input fasta file.

optional arguments:
  -h, --help            show this help message and exit
  --fastafile <file>    Input fasta file. Gzip supported. [required]
  --fq1 <file>          Input fastq 1 file. use this option if the headers of
                        your '--fastafile' does NOT have abundance information
                        BUT you WANT to filter sequence by their sequencing
                        abundances [optional]
  --fq2 <file>          Input fastq 2 file. use this option if the headers of
                        your '--fastafile' does NOT have abundance information
                        BUT you WANT to filter sequence by their sequencing
                        abundances [optional]
  --outprefix <STR>     output prefix
  --workdir <STR>       workdir [./]
  --thread_number <INT>
                        thread number [8]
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