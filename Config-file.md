# Configuration

## `extension_display_names`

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

