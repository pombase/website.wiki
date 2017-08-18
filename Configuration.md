# The configuration file

Most configuration is in the [[Configuration file|Config-file]].

# Adding a new external reference

At the moment there are two files to edit to add a new external reference.

## build_app.sh

https://github.com/pombase/website/blob/master/frontend/etc/build_app.sh

The "abbreviation" from the GO.xrf_abbs needs to be added to this line:

ABBREVS="AGI_LocusCode CDD DDJB EC ECOGENE EMBL  ...

## pombase_v2_config.json

Then the rest of the configuration need to be added to the "external_gene_references" section in this file in SVN:
pombe-embl/website/pombase_v2_config.json