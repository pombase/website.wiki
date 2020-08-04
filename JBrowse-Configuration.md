## Track configuration file

The main configuration file is in the [pombase-config Git repo](https://github.com/pombase/pombase-config/blob/master/website/pombase_jbrowse_track_metadata.csv)

This file is included in every nightly load.

### Metadata file columns

#### `data_type`

eg. "Chromatin binding" or "Poly(A) sites"

#### `display_in_jbrowse`

If "yes" this track will be displayed in JBrowse.  Use "no" for tracks that aren't ready.

#### `show_feature_label`

If "yes" the label will be shown beside the feature in the track.

#### `label`

The track label displayed to the user and also the key used by JBrowse to identify tracks internally.

#### `comment`

A free-text comment.  Ignore by JBrowse.

#### `assayed_gene_product`

Only required for chromatin binding data to specify the protein binding to chromatin

#### `background`

Any background alleles present in cells for technical purposes

#### `alleles`

Specify mutant alleles of interest to the experiment. WT designation ignores background mutations.
eg. pcr1delta or WT 

#### `Mutant(s)`


#### `mating_type`

Specify the mating type and ploidy. For vegetative cells haploid is assumed unless diploid is specified.
eg. h90 or h+ or h- or diploid

#### `conditions`

eg. YES, high temperature or glucose MM

#### `growth_phase_or_response`

eg. vegetative growth or meiosis or quiescence or glucose starvation or oxidative stress or heat shock

#### `strand`

"forward" or "reverse".  The default is no strand.

#### `assay_type`

eg. "DamID / tiling array", "NGS" or "mRNA end sequencing"

#### `first_author`

#### `publication_year`

#### `pmed_id`

PubMed ID if known.

#### `study_id`

eg. GSE41773 or E-MTAB-1154

#### `DB`

eg. GEO or ArrayExpress

#### `sample_id`

eg. GSM1024004 or ERS078453

#### `ensembl_source_name`

This field is copied from the Ensembl Genomes configuration file.  It's in our configuration file only for reference and can be removed any time.

#### `short_description`

Also from Ensembl Genomes.  It's included in our file in case it's useful.

#### `data_file_type`

"bigwig", "rnaseq", "GFF", "bed" or "vcf".

The data files for "rnaseq" should be `.bam` format.

#### `source_url`

The URL of the data file on pombase.org.  The files need to be uploaded to the server at Babraham.
