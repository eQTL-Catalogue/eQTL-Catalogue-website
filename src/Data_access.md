---
layout: default
title: Data access
group: "in_local_navigation"
order: 4
---

## Data access

### FTP downloads

Uniformly processed summary statistics and fine mapping results can be downloaded from our [FTP site](http://ftp.ebi.ac.uk/pub/databases/spot/eQTL/r8).

The metadata for all datasets can be found here: [release 8](https://github.com/eQTL-Catalogue/eQTL-Catalogue-resources/blob/master/data_tables/dataset_metadata_r8.tsv).

All file formats are explained [here](https://github.com/eQTL-Catalogue/eQTL-Catalogue-resources/blob/master/tabix/Columns.md).

The parquet files can be [queried](https://github.com/eQTL-Catalogue/eQTL-Catalogue-resources/blob/master/tutorials/querying_parquet_files_remotely.md) directly over FTP with DuckDB, thus removing the need to download the very large nominal summary statistics files. 

### Fine-mapped credible sets
Fine mapping results for individual datasets can be downloaded from here: [release 8](https://ftp.ebi.ac.uk/pub/databases/spot/eQTL/r8/susie/), [release 7](http://ftp.ebi.ac.uk/pub/databases/spot/eQTL/susie/).

Merged credible set files for all quantification methods can be downloaded from here: [release 8](https://doi.org/10.5281/zenodo.22846841), [release 7](https://doi.org/10.5281/zenodo.23350543).

### ELIXIR-Estonia eQTL Catalogue Browser
ELIXIR-Estonia has developed an interactive [eQTL Catalogue Browser](https://elixir.ut.ee/eqtl/), where you can quickly check if your variant of interest overlaps a molecular QTL credible set. The browser also provides boxplots and read coverage plots to improve the interpretation of splicing QTLs.

#### Examples
* Inflammatory bowel disease lead variant at the PDGFB locus: [rs2413583](https://elixir.ut.ee/eqtl/?rsid=rs2413583)

### Tabix (release 7)

Tabix access has now been deprecated, but remains available for legacy release 7 [datasets](https://github.com/eQTL-Catalogue/eQTL-Catalogue-resources/blob/master/data_tables/dataset_metadata_r7.tsv). The URLs of all individual tab-delimited files together with metadata can be found [here](https://github.com/kauralasoo/eQTL-Catalogue-resources/blob/master/tabix/).


Instead of downloading the full tab-delimited files from the FTP, you can also use [tabix](http://www.htslib.org/doc/tabix.1.html) to access specific regions from those files. For example, to fetch the association between [rs4239702](http://www.ensembl.org/Homo_sapiens/Variation/Explore?r=20:46120112-46121112;v=rs4239702;vdb=variation;vf=528871173) variant and all genes in the +/- 1Mb window in the monocyte samples from the BLUEPRINT study (QTD000021), you can use the following command:

```console
tabix ftp://ftp.ebi.ac.uk/pub/databases/spot/eQTL/sumstats/QTS000002/QTD000021/QTD000021.all.tsv.gz 20:46120612-46120613
```

You can also use curl to access column names:
```console
curl -s ftp://ftp.ebi.ac.uk/pub/databases/spot/eQTL/sumstats/QTS000002/QTD000021/QTD000021.all.tsv.gz | zcat | head -n 1
```

However, please note that frequent tabix requests to the FTP server are sometimes interpreted as denial-of-service (DoS) attacks by the EBI firewall. This can result in your IP address being blacklisted which then needs to be manually whitelisted again. The root cause is that both tabix requests and DoS attacks on the FTP manifest as frequent incomplete file download attempts in a short period of time. We thus recommend limiting the frequency of tabix requests (e.g. one request in every couple of seconds) or downloading the full summary statistics files if many requests need to be made.


## Tutorials

* [Querying eQTL Catalogue parquet files without downloading them](https://github.com/eQTL-Catalogue/eQTL-Catalogue-resources/blob/master/tutorials/querying_parquet_files_remotely.md)
* [Using tabix in R to fetch summary statistics and perform colocalisation (release 7)](http://htmlpreview.github.io/?https://github.com/kauralasoo/eQTL-Catalogue-resources/blob/master/tutorials/tabix_use_case.html)

## Frequently Asked Questions (FAQ)
#### Which allele is the effect allele? 
The ALT allele is always the effect allele. See [here](https://github.com/eQTL-Catalogue/eQTL-Catalogue-resources/blob/master/tabix/Columns.md) for the full description of the summary statistics data fields. 

#### How are multiple rsids handled?
We store one rsid per line in our summary staistics files. Thus, if a single variant maps to multiple rsids in dbSNP v151, then summary statistics from this variant will be duplicated over multiple rows. This simplifies querying by rsid, but we recommend removing duplicate entires before any downstream analysis (e.g. colocalisation) as is done in this [tutorial](http://htmlpreview.github.io/?https://github.com/kauralasoo/eQTL-Catalogue-resources/blob/master/tutorials/tabix_use_case.html). 

#### How are multi-allelic variants handled?
Multi-allelic variants are included in the analysis, but they are split over multiple and have unique ALT alleles and variant IDs (but might have the same rsids).

#### Do you also map QTLs on the X chromsome?
X chromosome QTLs were added in release 5. List of studies with X chromosome QTLs can be found [here](https://github.com/eQTL-Catalogue/eQTL-Catalogue-resources/blob/master/data_tables/chrX_genotypes.tsv).

#### Can you provide access to additional data not described on this page?
We often get requests to access additional data that are not available from our FTP server or the eQTL Catalogue browser. Most commonly, these involve full nominal summary statistics for all tested exons or leafcutter junctions in a subset of eQTL Catalogue tissues or datasets. Unfortunately, we do not store these results long term due to space constraints, and we are thus unable to respond to such individual _ad hoc_ requests.