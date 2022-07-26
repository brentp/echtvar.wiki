`echtvar` requires annotation and annotated data to be in VCF format.
This precludes common errors and enables us to detect and report problems with user-supplied files.

We have several examples of taking non-VCF data and creating `echtvar` archives from it:

+ [converting dbscSNV to echtvar](https://github.com/brentp/echtvar/wiki/dbscSNV-example)
+ [dbNSFP conversion to echtvar archive](https://github.com/brentp/echtvar/blob/main/scripts/dbnsfp.py)
+ [create an echtvar annotation archive for CADD](https://github.com/brentp/echtvar/tree/main/examples/cadd)
+ [script to process cosmic](https://github.com/roysomak4/cosmic-preprocess) from Roy Somak