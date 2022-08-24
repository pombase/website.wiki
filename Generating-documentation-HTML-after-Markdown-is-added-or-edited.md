[[Get a copy of the website code|Get-a-copy-of-the-website-code]], then, in the top-level directory run:

```
./etc/update_generated_files.sh <WEBSITE-CONFIG-PATH>/pombase_v2_config.json <CURATION-REPOSITORY>/data_files/
```

The main output is written to `src/app/documentation/docs/docs.component.html`.  When viewed in a browser, it's one big page with no style and internal links don't work.  But it's useful for checking basic formatting like tables and lists.

This command is run automatically during the release process but it is still useful for checking the HTML output when editing the Markdown files.

Requirements:

  - [Pandoc](https://pandoc.org/)
    - available as a Ubuntu package: "pandoc"
    - v2.9.2.1 (latest from Ubuntu) definitely works and versions back to v2.2 should be OK too
  - Perl modules: YAML and JSON
     - apt install libyaml-perl libjson-perl
     - versions shouldn't matter
  - curl
  - jq (Ubunutu package: "jq")

To install the dependencies in mac:

```bash
brew install pandoc
brew install jq

# perl modules
# update perl package manager
sudo perl -MCPAN -e 'install Bundle::CPAN' # might take ages
sudo perl -MCPAN -e 'install Text::CSV'
sudo perl -MCPAN -e 'install YAML::LibYAML'
sudo perl -MCPAN -e 'install JSON::XS'
```
If that does not work, see: https://formyfriendswithmacs.com/cpan.html

#### Checking links

The internal links in the Markdown file can be checked with:

```
./etc/check_docs_broken_links.pl src/docs src/assets <WEBSITE-CONFIG-PATH>/pombase_v2_config.json
```

This check is also performed using a GitHub Action on every "git push".

#### Converting from word documents to html

You may want to write documentation using word, but then include it in the website as markdown. You can convert word documents to markdown using pandoc:

```bash
# -t commonmark to use regular markdown as the output
# --wrap to prevent markdown from wrapping lines with `<` characters
pandoc -t commonmark -f docx --wrap=none doc.docx>test.md
```

Current status: [![Test status](https://github.com/pombase/website/actions/workflows/test-website.yml/badge.svg)](https://github.com/pombase/website/actions/workflows/test-website.yml)