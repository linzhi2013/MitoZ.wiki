```bash
$ mitoz annotate -h
usage: mitoz annotate [-h] [--workdir <STR>] --outprefix <STR>
                      [--thread_number <INT>] --fastafiles <STR> [<STR> ...]
                      [--fq1 <file>] [--fq2 <file>] [--profiles_dir <STR>]
                      [--species_name <STR>] [--genetic_code <INT>]
                      [--clade {Chordata,Arthropoda,Echinodermata,Annelida-segmented-worms,Bryozoa,Mollusca,Nematoda,Nemertea-ribbon-worms,Porifera-sponges}]

Annotate PCGs, tRNA and rRNA genes.

optional arguments:
  -h, --help            show this help message and exit
  --workdir <STR>       workdir [./]
  --outprefix <STR>     output prefix [required]
  --thread_number <INT>
                        thread number [8]
  --fastafiles <file1> [<file2> ...]
                        fasta file(s) [required]
  --fq1 <file>          Fastq1 file if you want to visualize the depth
                        distribution
  --fq2 <file>          Fastq2 file if you want to visualize the depth
                        distribution
  --profiles_dir <STR>  Directory cotaining 'CDS_HMM/', 'MT_database/' and
                        'rRNA_CM/'. [/home/gmeng/.conda/envs/mybase/envs/mitoz
                        _3.0/lib/python3.6/site-packages/mitoz/profiles]
  --species_name <STR>  species name to use in output genbank file ['Test
                        sp.']
  --genetic_code <INT>  which genetic code table to use? 'auto' means
                        determined by '--clade' option. [auto]
  --clade {Chordata,Arthropoda,Echinodermata,Annelida-segmented-worms,Bryozoa,Mollusca,Nematoda,Nemertea-ribbon-worms,Porifera-sponges}
                        which clade does your species belong to? [Arthropoda]
```

**Note: The `--fastafiles` option allows you to provide multiple fasta files (i.e., multiple samples, one fasta file containing ONE mitogenome). This is convenient if you want to annotate many mitogenomes with MitoZ.**
