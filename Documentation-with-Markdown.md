## Structure

There is now a directory to contain Markdown documentation:
  https://github.com/pombase/website/tree/master/src/docs

The plan is to have a sub-directory of docs for each of the documentation paths (so "about/", "help/", "community/" etc.)
[[Updating the documentation HTML files|Updating-the-documentation]]
Each directory will also contain a "menu.md" file containing the Markdown that should appear in the menu at the left.  And an "index.md" which contains the content you should see when you go to eg. http://www.pombase.org/community/
(ie. you go to a section but don't specify which page)

## Markdown

Here's an example Markdown file:
  https://raw.githubusercontent.com/pombase/website/master/src/docs/community/fission-yeast-community-curation-project.md

GitHub renders Markdown into nice HTML by default:
  https://github.com/pombase/website/blob/master/src/docs/community/fission-yeast-community-curation-project.md

There are a few sample pages linked to from the "Docs" section of the main page:
  http://pombase2.bioinformatics.nz/

## Releasing changes

If you make changes, Kim will need to re-release the site (for now, we hope to make that more automatic that at some point).  Let Kim know if you make changes.  It generally takes 5-10 minutes to-release.


The pages can be edited online via GitHub or locally.  GitHub renders the Markdown files as HTML so you can view them live(-ish).  Unfortunately it does a bad job on tables that don't have headers.  eg.
  https://github.com/pombase/website/blob/master/src/docs/about/index.md

~~The documentation HTML files need to be updated and committed to Git when the Markdown files change.  Kim can do this or you can follow [[HTML file update instructions|Updating-the-documentation]] if you have Pandoc installed.~~

NOTE 2019-05-19: this now happens automatically during the release process but it is still useful for checking the HTML output

## Tables

If you have a table with a header it needs to be formatted like this:

    |some header | other header|
    |------------|-------------|
    |value 1     | value 2     |
    |some data   | other data  |

which renders as:

|some header | other header|
|-------|------|
|value 1      | value 2   |
|some data | other data|

The amount of whitespace doesn't matter and the numbers dashes doesn't either.  So that second like could be: "|-|-|"

You need as many sets of dashes as you have columns.  eg. "|-|-|-|" for a three column table.

If you don't have a header you still need the "|-|-|" for it to display properly on the web site.  It won't display properly on GitHub without a header though.

Here's a tool for creating tables in the right format:
-  http://www.tablesgenerator.com/markdown_tables
It can even import CSV files.

## Editing

This editor shows the HTML version of the Markdown text as you type, including tables:
https://stackedit.io/editor

## Pandoc

For the PomBase v2 pages the markdown files are being processed with Pandoc which has a very comprehensive implementation of Markdown:
  http://pandoc.org/MANUAL.html#pandocs-markdown

Pandoc has lots of options and features so I'm sure it will cope with most of our documentation needs.

### Embedded HTML

One helpful Markdown feature that we may need is the ability to stick arbitrary HTML in the file.  This might help with moving some of the more complicated pages across 

eg.

    - some list item
    - other item

    <bold>
       BOLD text
    </bold>
    <img src="http://pombase2.bioinformatics.nz/assets/pombase-logo.png"/>

    # Some other text

renders as:

----

- some list item
- other item

**BOLD text**
<img src="http://www.pombase.org/assets/pombase-logo-small.png"/>

# Some other text

----

## Internal PomBase v2 page links

If you need to link to another page in PomBase v2, use path without the `http://pombase2.bioinformatics.nz/` bit.  eg. `[Mailing lists](community/mailing-lists)`

There are two examples in the menu.md for the community section:
  https://raw.githubusercontent.com/pombase/website/master/src/docs/community/menu.md

You can link to any page, including gene pages.  eg. `[cdc2 page](gene/SPCC1739.11c)`

## Link to advanced query results

The syntax is:

    <app-query-link [goToResults]="true" [linkText]="'Some description'"
          [predefinedQueryId]="'some_predefined_query_id'">
    </app-query-link>

Where `some_predefined_query_id` is the ID of a [predefined query in the config file](https://github.com/pombase/website/wiki/Config-file#predefined_queries)

The `Some description` can be text except single and double quotes.  The surrounding single and double quotes are required.  To have a double quote appear on the web page use the HTML escape sequence `&quot;`.  eg.

    [linkText]="'Quote just &quot;one&quot; word'"

## News items

News items should be added to this directory: https://github.com/pombase/website/tree/master/src/docs/news/

The file names should begin with the dateand end with ".md"
eg. "2018-10-24-some-new-news-item.md"

Each file should contain a `###` header as it's first line. eg.

```
### New book chapter about PomBase
```

There are two optional directives that can be added just after the header:

```
 <!-- pombase_flags: frontpage -->
 <!-- newsfeed_thumbnail: book_chapter.png -->
```

The `<!-- pombase_flags: frontpage -->` directive will make the item appear on the front page.

The `<!-- newsfeed_thumbnail: book_chapter.png -->` directive specifies the thumbnail to use (if any).  The thumbnail images should be 32x32 pixels and should be added to this directory: https://github.com/pombase/website/tree/master/src/assets/newsfeed/

## FAQ items

FAQ items should be added to this directory: https://github.com/pombase/website/tree/master/src/docs/faq/

The file names should end with ".md"

Each file should contain a `#` header as it's first line. eg.

```
# Can I download all *S. pombe* phenotype data?
```

A `pombase_categories` directive should be added just under the header line:

```
 <!-- pombase_categories: Finding data,Using ontologies -->
```

If the FAQ file does not contain a `pombase_categories` directive it won't appear in any category.

# Issues

See: [#239](/pombase/website/issues/239) and [#254](/pombase/website/issues/254)
