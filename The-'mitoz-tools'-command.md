```bash
$ mitoz-tools
usage: mitoz-tools [-h] [--version]
                   {bold_identification,taxonomy_ranks,msaconverter,gbseqextractor}
                   ...

This file is part of MitoZ.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH
REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY
AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT,
INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM
LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE
OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR
PERFORMANCE OF THIS SOFTWARE. REVERSE ENGINEERING IS STRICTLY PROHIBITED.

COPYRIGHT 2019-2022 Guanliang Meng. ALL RIGHTS RESERVED.

positional arguments:
  {bold_identification,taxonomy_ranks,msaconverter,gbseqextractor}
    bold_identification
                        To identify taxa of given sequences from BOLD
                        (http://www.boldsystems.org/).
    taxonomy_ranks      To get the lineage information of input taxid, species
                        name, or higher ranks
    msaconverter        Convert multiple-sequence-alignment into different
                        formats.
    gbseqextractor      Extract any CDS or rNRA or tRNA DNA sequences of genes
                        from Genbank file.

optional arguments:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
```