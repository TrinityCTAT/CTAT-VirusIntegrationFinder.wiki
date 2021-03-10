# CTAT - Virus Integration Finder (ctat-VIF)

VirusIntegrationFinder (ctat-VIF) is a module of the [Trinity Cancer Transcriptome Analysis Toolkit](https://github.com/NCIP/Trinity_CTAT/wiki) and used to identify virus insertion sites within the human genome.  VIF leverages the [STAR aligner](https://github.com/alexdobin/STAR) to identify chimeric NGS read alignments involving the human genome and a database of viral sequences. 

ctat-VIF operates to:
- capture evidence of virus-matching reads (consistent with an infection)
- identify and quantify evidence for viral insertion sites in the human genome
- provide interactive visualizations for evidence of virus-mapped reads and virus insertion sites


# Obtaining and Installing VirusIntegrationFinder (ctat-VIF)

See [VIF Installation Instructions wiki page](VIF_InstallationInstructions) for details. 


#  Running ctat-VIF

ctat-VIF requires as input Illumina NGS reads, which can be DNA-seq or RNA-seq, a [CTAT genome lib](https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/), and a user-supplied fasta-formatted file of candidate viral sequences.

The simplest execution would be:

```
ctat-VIF.py --left_fq reads_1.fastq \
            --right_fq reads_2.fastq \
            --genome_lib_dir /path/to/ctat_genome_lib_dir \
            --viral_db_fasta viruses.fasta
```

>If viral genome annotations are available in gtf format, they can also be supplied as input via the --viral_db_gtf parameter.

>run 'ctat-VIF.py --help' for full usage info.



# ctat-VIF Outputs

ctat-VIF includes tab-delimited summaries of counts of reads corresponding to the virus insertion sites, counts of reads mapping to the different viral genome targets, and various plots and interactive genome views for interrogating these data.  Outputs are detailed below, all based on the [included sample data](https://github.com/broadinstitute/CTAT-VirusIntegrationFinder/tree/master/testing).

## Virus insertion site candidates and read counts

```


```



# Acknowledgements

VIF was developed in collaboration with [Cristina Montagna](https://einsteinmed.org/faculty/9868/cristina-montagna/), [Jack Lenz](https://einsteinmed.org/faculty/5349/jack-lenz/), and [Anne Van Arsdale](https://einsteinmed.org/faculty/13210/anne-van-arsdale/) at Albert Einstein College of Medicine, along with [Brian Haas](https://personal.broadinstitute.org/bhaas/) and [Joshua Gould](https://scholar.google.com/citations?user=qIfjJjIAAAAJ&hl=en) at the Broad Institute, and [Alexander Dobin](https://www.cshl.edu/research/faculty-staff/alexander-dobin/) at Cold Spring Harbor Laboratory.


