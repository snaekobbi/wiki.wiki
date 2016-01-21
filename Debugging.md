# XProc debugging

## Known issues
- no stack traces from Calabash
- sometimes Calabash gives you a line number in an XProc file, sometimes not
- Calabash never gives you detailed information about an XSLT compilation error
- ...

## Tips and tricks

### Use Oxygen
**TODO**: @josteinaj could you briefly explain how you have set up Oxygen to make debugging easier?

(see also: chapter 2. _"Using oXygen to validate DTBook and (X)HTML5"_ in [Developer guide for the Nordic EPUB3/DTBook Migrator](http://nlbdev.github.io/nordic-epub3-dtbook-migrator/dev-guide/))

[Example of debugging XProc with oXygen](https://gist.github.com/josteinaj/7de65c722811e73a2ef7)

### p:for-each
By using `p:for-each` in your XProc files you can print intermediary documents to the log. For this the log level in `src/test/resources/logback.xml` needs to be set to "TRACE".

### Test your XSLTs separately with XSpec
This will give you more detailed error descriptions compared to when you invoke the XSLT through Calabash.

### Commenting and print statements
Often debugging will come down to commenting/uncommenting code and printing messages. In XSLT, `xsl:message` can be used to print messages to STDOUT when you are running it through XProcSpec. Commit [daisy/xproc-maven-plugin@dd72ea3](https://github.com/daisy/xproc-maven-plugin/commit/dd72ea3fab001ad588ec3b860e3a8cf43153212a) is required for this to work.
