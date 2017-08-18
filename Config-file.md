## File location

The config file is in SVN: `pombe-embl/website/pombase_v2_config.json`

The following setting are available:

## `extension_display_names`

To appear in the "Target of" part of the gene page the annotation must have a extension relation that matches a "rel_name" in this section.  Some items have a "if_descendent_of" setting.  If that is present then the term in the annotation must be a descendent of the configured term.

eg.

    {                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       
      "rel_name": "has_direct_input",                                                                                                                                                                                                                                                                                                                                                                                                                                                       
      "if_descendent_of": "GO:0003824",                                                                                                                                                                                                                                                                                                                                                                                                                                                     
      "display_name": "has substrate",                                                                                                                                                                                                                                                                                                                                                                                                                                                      
      "reciprocal_display": "substrate of"                                                                                                                                                                                                                                                                                                                                                                                                                                                  
    },                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            
This will match any annotation where the term is a descendent of "GO:0003824" and has "has_direct_input" as a extension relation.

The string in the "reciprocal_display" field is used in the "Relationship" column of the target of gene page section.

## `external_gene_references`

See the ["Adding a new external reference"](https://github.com/pombase/website/wiki/Configuration#adding-a-new-external-reference).

Sub-fields of `external_gene_references`:

### `ref_type`

The string to appear in the first column of the external references table

### `feature_types`

This reference will only appear on gene page with these types.  Some be an array with the values "mRNA gene" and/or "pseudogene".  It can also be "ALL" so it will appear on all pages including RNA gene pages.

### `name`

The string to appear in column 2.

### `description`

Column 4 contents.

### `field_name`

The field of the gene to substitute into the configured URL.

Possibilities:

- `uniquename`: the systematic ID
- `name`: the gene name
- `uniprot_identifier`
- `orfeome_identifier`

and the special case: `NCBI_ALL_IDS` which will create a string containing name, uniquename and synonyms suitable for a link to PubMed.

### `url`

The URL of the external site.  The `<<IDENTIFIER>>` in the string will be replaced with the value of the field set with the `field_name` setting.

### `go_xrf_abbrev`

Instead of providing a `url` you can provide a database abbreviation that matches an entry in `GO.xrf_abbs`

## `extension_relation_order`

## `evidence_types`

## `cv_config`

There is a configuration item here for each ontology annotation section on the gene pages.

Attributes:

### `feature_type`

This defaults to "gene" and is set to "genotype" for the phenotype annotation sections.

### `display_name`

The title to use at the top of the section.  eg. "Single allele phenotype"

### `filters`

The `filters` item is a list of the configuration for the filters that should shown for this section.

Attributes:

#### `display_name`

The name for the filter that is shown to the user.

#### `filter_type`

A unique identifier for this filter.  eg. "evidence"

#### `detailed_view_only`

Should be "true" for filters the should only be shown in the detail (non-summary) view

#### `term_categories`

For `term` type filters this is used to group the annotation by ancestor term.  Each category has:

 - a `display_name` like "Normal process"
 - an ancestors list with the ancestor term ID and the relation to follow to get to the ancestor

There can be multiple ancestors per category.  The category will contain all terms that have any of the configured ancestors.

#### `evidence_categories`

Each has:

 - a `display_name` like "Western blot"
 - an `evidence_codes` list

The evidence codes can be any case.  They shouldn't have the word "evidence" at the end.  eg. use "Western blot" not "Western blot evidence".  That's because we have both versions in Chado (needs fixing) so the web code checks for annotations with and without the " evidence" at the end as the evidence code.

### `summary_relations_to_hide`

### `summary_gene_relations_to_collect`

