# Preparing CTAT-VIF Genome and Virus Resources

>This assumes that you have already installed your chosen [CTAT Genome Library](https://github.com/STAR-Fusion/STAR-Fusion/wiki/STAR-Fusion-release-and-CTAT-Genome-Lib-Compatibility-Matrix).

Obtain our customized human virus database: [virus_db.nr.fasta](https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/VIRUS_INSERTION_FINDING_LIB_SUPPLEMENT/virus_db.nr.fasta)

Install the virus database into the CTAT genome library using the utility included in the CTAT-VirusIntegrationFinder software package like so:

```
CTAT-VirusIntegrationFinder/prep_genome_lib/ctat-vif-lib-integration.py \
    --virus_db virus_db.nr.fasta \
    --genome_lib_dir /path/to/your/ctat_genome_lib_base_dir \
    --CPU 4 # use however many threads you'd like for the STAR index build process.

```

Once the above process completes, you'll find a VIF/ subdirectory in your CTAT genome library that contains the viral fasta database and a STAR index that combines the human genome with the viral database.  These additional resources will be leverage by ctat-vif in addition to those provided as part of the standard CTAT genome library.




# Background Info:  How the virus database fasta was originally compiled

>Nothing to do here wrt setting up CTAT-VIF... just info on how the above virus fasta file was constructed.

Below is documentation on how we created the virus database that's used with CTAT-VirusIntegrationFinder (CTAT-VIF).

Human viruses were downloaded from http://www.virusite.org

The list of human viruses were downloaded with parameter setting 'group=human' as file 'human_viruses.list.csv'.

All virus sequences from virusite.org were downloaded as 'genomes.fasta'

and then the subset of human viruses were extracted via:

```
CTAT-VirusIntegrationFinder/util/misc/extract_human_viruses.py | \
    perl -lane 's/_complete_(sequence|genome)//; s/refseq_//; print;'\
    >  human_viruses.fasta 
```

We prepended 143 HPV sequences to this fasta file as obtained from collaborating researchers.

To exclude additional occurrences of non-unique stretches of sequence (that would otherwise confound uniq chimeric read detection), were masked additional occurrences like so - requiring that every stretch of 100 basepairs is uniquely represented by sequences in the fasta file and additional found occurrences are masked with N characters:

```
CTAT-VirusIntegrationFinder/util/misc/mask_nonunique_kmers_except_first_occurrence.py \
    human_viruses.fasta 100 \
    > Virus_db.nonUnq100bMsk.fasta
```

Sequences having at least 90% of their sequence length masked by the above were removed from the database like so:

```
CTAT-VirusIntegrationFinder/util/misc/filter_by_fraction_masked.py \
     Virus_db_Dec072021.nonUnq100bMsk.fasta 0.9 \
    > Virus_db_Dec072021.nonUnq100bMsk.filt90.fasta
```

This final fasta file was renamed as [virus_db.fasta]( https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/VIRUS_INSERTION_FINDING_LIB_SUPPLEMENT/) and is included as part of supplementary data resources to be used with CTAT-VIF.
