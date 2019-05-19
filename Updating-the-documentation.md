
**NOTE 2019-05-19: this now happens automatically during the release process but it is still useful for checking the HTML output**

After changes to news or documentation, the Markdown files need to be processed into HTML using this command:
```
./etc/update_generated_files.sh /var/pomcur/sources/go-svn/doc/GO.xrf_abbs ~/pombase-config/website/pombase_v2_config.json
```

Pandoc 1.19 must be in the path for this to work.

The command will update the documentation HTML files.  The changes will need to be committed to Git.
