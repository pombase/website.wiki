# `cv_config`

## `filters`

The `filters` item is a list of the filters that should shown for each annotation type.

Filter types:

### `term`

#### `display_name`

The name for this filter shown to the user.

#### `categories`

A category divides the annotation by ancestor.  Each category has:

 - a `display_name` like "Normal process"
 - an ancestors list with the ancestor term ID and the relation to follow to get to the ancestor

There can be multiple ancestors per category.  The category will contain all terms that have any of the configured ancestors.


