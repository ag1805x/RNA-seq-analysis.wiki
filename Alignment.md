`hisat2 -p <thread#> --dta -x <path_to_ref_genome_index> -U/-1/-2 *.fastq.gz -S *.sam --un-gz <filename> --summary-file *.txt --met-file *.txt -t -5 # -3 #`

 --met-file : outputs a metrics file for the alignment

 -un-gz : gives output of unaligned sequences

 --dta : mentions output format for transcript assemblers

 -p : mention the number of threads to use

 -x : path to the reference genome annotation

 -U/-1/-2 : path to the reads file to be aligned. -U for SE and -1,-2 for PE

 --summary-file : generates a summary file, mention a name for output

 -5/-3 : The number of bases to trim from 5’/3’ ends. (improves mapping %)

