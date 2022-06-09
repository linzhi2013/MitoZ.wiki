You can use this subcommand to filter your raw fastq data, and subsample part of the resulting clean data (via the `--data_size_for_mt_assembly` option).

```bash
$ mitoz filter  -h
usage: mitoz filter [-h] --fq1 <file> [--fq2 <file>] [--phred64]
                    [--outprefix <str>] [--fastq_read_length <INT>]
                    [--data_size_for_mt_assembly <float>]
                    [--filter_other_para <str>] [--thread_number <int>]
                    [--workdir <directory>] [--workdir_done <directory>]
                    [--workdir_log <directory>]

Filter input fastq reads.

optional arguments:
  -h, --help            show this help message and exit
  --fq1 <file>          Fastq1 file
  --fq2 <file>          Fastq2 file
  --phred64             Are the fastq phred64 encoded? [False]
  --outprefix <str>     output prefix [out]
  --fastq_read_length <INT>
                        read length of fastq reads, used to split clean fastq
                        files. [150]
  --data_size_for_mt_assembly <float>
                        Data size (GB) used for mitochondrial genome assembly,
                        it is recommmended to be less than 8 GB. Set to 0 if
                        you want to use ALL clean data. [5]
  --filter_other_para <str>
                        other parar. []
  --thread_number <int>
                        thread number [4]
  --workdir <directory>
                        working directory [./]
  --workdir_done <directory>
                        done directory [./done]
  --workdir_log <directory>
                        log directory [./log]
```