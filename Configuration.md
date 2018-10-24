# The configuration file

Most configuration is in the [[main configuration file|Config-file]].

# Adding a new external reference

At the moment there are two potential files to edit to add a new external reference, the [[config file|Config-file]] and `update_generated_files.sh`.

Edit the "external_gene_references" section in the main config file and add a new configuration.  If the database has an entry in the `GO.xrf_abbs` file, add a "go_xrf_abbrev" field to the new configuration that matches the "abbreviation" in `GO.xrf_abbs`.  Then add the ID of the external DB to `update_generated_files.sh`.

If there isn't a `GO.xrf_abbs` entry add a `url` field to the new configuration.

See the [config file](https://github.com/pombase/website/wiki/Config-file#external_gene_references) page for more detail.

## `update_generated_files.sh`

Location:
https://github.com/pombase/website/blob/master/frontend/etc/update_generated_files.sh

The "abbreviation" from the GO.xrf_abbs needs to be added to this line:

ABBREVS="AGI_LocusCode CDD DDJB EC ECOGENE EMBL  ...

# QuiLT / visualisation tool

The configuration is in the main website config file (`pombe-embl/website/pombase_v2_config.json` in SVN).
Look for:

```json
  "gene_results": {
    "visualisation": {
       "columns": {
       } 
    }
  }
```

The `columns` section is a list with one element for each column.  The order of the elements is the order the columns are displayed.

## The QuiLT `columns` config

Each column has these settings:

  - `name` - the internal name for this column which is not displayed
  - `display_name` - the name shown in the website
  - `column_type` - can be:
       - `attribute` - for values that are strings
       - `ortholog`
       - `ontology_term` - for data with a term ID and a name
  - `attr_values` - see below
