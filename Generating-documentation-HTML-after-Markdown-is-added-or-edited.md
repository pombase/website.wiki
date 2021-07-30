[[Get a copy of the website code|Get-a-copy-of-the-website-code]], then, in the top-level directory run:

```sh
./etc/update_generated_files.sh <WEBSITE-CONFIG-PATH>/pombase_v2_config.json
```

This command is run automatically during the release process but it is still useful for checking the HTML output when editing the Markdown files.

Requirements:

  - [Pandoc](https://pandoc.org/)
    - available as a Ubuntu package: "pandoc"
    - v2.9.2 definitely works and versions back to v2.2 should be OK too
  - Perl modules: YAML and JSON
     - apt install libyaml-perl libjson-perl
     - versions shouldn't matter

