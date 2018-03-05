## Track configuration file

The main configuration file is in SVN: `pombe-embl/website/pombase_jbrowse_track_metadata.csv`

This file is included in every nightly load.

Columns:

### `data_type`

eg. "Chromatin binding" or "Poly(A) sites"

### `display_in_jbrowse`

If "yes" this track will be displayed in JBrowse.  Use "no" for tracks that aren't ready.

### `label`

The track label displayed to the user and also the key used by JBrowse to identify tracks internally.

### `assay_type`

eg. "DamID / tiling array", "NGS" or "mRNA end sequencing"

### `first_author`

### `publication_date`

### `pmed_id`

PubMed ID if known.

### `array_express_id`

### `geo_id`

### `ena_study_id`

### `extra_db_id`

### `ensembl_source_name`

This field is copied from the Ensembl Genomes configuration file.  It's in our configuration file only for reference and can be removed any time.

### `short_description`

Also from Ensembl Genomes.  It's included in our file in case it's useful.

### `data_file_type`

Only two type are supported at the moment: "bigwig" and "rnaseq"

The data files for "rnaseq" should be BAM format.

### `source_url`

The URL of the data file.  The URLs don't necessarily have to be hosted on www.pombase.org.  Any URL to a datafile will work.

Currently the files need to be uploaded to the server at Babraham.
