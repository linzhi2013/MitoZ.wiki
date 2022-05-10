# 1. Circularity problem and its solution

**Description**: In the assembly step, MitoZ found the mitochondrial genome is circular already, but this information is not parsed to the annotation result.

**How to check**:

Have a look at the file `mt_assembly/mitoAssemble/K*/*.mitoAssemble.K*.overlap_information`, it may have something like this:

```
>C3252271 overlap between 5' and 3' are 52bp
TGAACGGAATAGTTGGTAATTAGTTTAATCAAAACAAATGATTTCGACTCA
```
and check the file `mt_assembly/mitoAssemble/K*/*.mitoAssemble.K*.mitogenome.fa`:

```bash
$ head -1  mt_assembly/mitoAssemble/K*/*.mitoAssemble.K*.mitogenome.fa
>C3252271 topology=circular
```
Because this overlapping region is quite long and not simple repeats (say `AAAAAAAA`), (in most cases) we can safely say that we have got a circular mitochondrial genome (there are methods to verify this, see XXX).

But in the `summary.txt` file from the annotation step, it says `Circularity No`:
```
#Seq_id        Length(bp)     Circularity    Closely_related_species
C3252271       16597          no             Onychomys leucogaster

#Seq_id        Start  End    Length(bp) Direction  Type   Gene_name  Gene_prodcut                      Total_freq_occurred
--------------------------------------------------------------------------------------------------------------------------
C3252271       14     82     69         +          tRNA   trnR(ucg)  tRNA-Arg                          1
C3252271       84     381    298        +          CDS    ND4L       NADH dehydrogenase subunit 4L     1
.
.
.
C3252271       14568  14772  205        +          CDS    ATP8       ATP synthase F0 subunit 8         1
C3252271       14729  15410  682        +          CDS    ATP6       ATP synthase F0 subunit 6         1
C3252271       16193  16262  70         +          tRNA   trnG(ucc)  tRNA-Gly                          1
C3252271       16262  >16598 337        +          CDS    ND3        NADH dehydrogenase subunit 3      1
```

Here, the **ND3** cannot find its stop codon, but because this sequence is actually circular already, the stop codon of ND3 is at the 5' end of this sequence.

In this case, you can simply manually change the breakpoint of the mitochondrial genome. But be careful, you should find a breakpoint where there is no gene (especially overlapping regions of different genes), for example, here `16262` is not a good position. Instead, Any positions between `14722` and `14729` can be chosen. After this, you can re-annotate the sequence using the `mitoz annotate` command.


To do:
- Automatically copy the `mt_assembly/mitoAssemble/K*/*.mitoAssemble.K*.overlap_information` files into the final resulting directory.
- Use another Circularity check script (I remember I have written one?) which can be aware of the simple repeats
- Correctly parse the Circularity information to the annotation step.

# 2. Simple repeats found in overlapping region

Say we have this file `mt_assembly/mitoAssemble/K51/*.mitoAssemble.K51.overlap_information`:
```
>C3892882 overlap between 5' and 3' are 9bp
TTTTTTTT
```
and we have this file `mt_assembly/mitoAssemble/K51/*.mitoAssemble.K51.mitogenome.fa`: 
```
>C3892882 topology=circular
```

In this case, it is dubious that the assembled mt genome is circular. In this case, you can just treat the sequence as linear, or try to assemble the mt genome with different kmers (larger or smaller), which might be able to overcome the simple repeat problem. This depends on the goal of your study, e.g., if you are going to use only the PCGs for subsequent analysis and you have got all PCGs already, then a circular (complete) mt genome does not help.


# 3. core error

During testing, when I submit the job to SGE for running, sometimes it generates a core dump file (e.g. `core.81923`) in the annotation step, do not know the exact reason yet. But when I locally re-run the command, the problem resolves.
