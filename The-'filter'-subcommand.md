```bash
$ mitoz filter -h
usage: mitoz filter [-h] --fq1 <file> [--fq2 <file>] [--phred64]
                    [--outprefix <str>] [--filter_other_para <str>]
                    [--thread_number <int>] [--workdir <directory>]
                    [--workdir_done <directory>] [--workdir_log <directory>]

Filter input fastq reads.

optional arguments:
  -h, --help            show this help message and exit
  --fq1 <file>          Fastq1 file
  --fq2 <file>          Fastq2 file
  --phred64             Are the fastq phred64 encoded? [False]
  --outprefix <str>     output prefix [out]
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