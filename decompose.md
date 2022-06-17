echtvar requires variants to have a single alternate allele per line. Many variant callers will output **multi-allelic** variants, having multiple alternate alleles per line. In gnomAD, for example, more than 10% of variants are multi-allelic, however, the distributed files are **decomposed** so that there is always only one alternate allele per VCF record.

Users can decompose their variants for use by `echtvar` and other tools with the following command:

```
bcftools norm -m $input_vcf -w 10000 -f $fasta -O b -o $clean_bcf
```