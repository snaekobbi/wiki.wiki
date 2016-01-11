Pipeline modules are the JAR files (OSGi bundles) that contain all the conversion logic and that are "run" by the Pipeline framework. In general a module is either a "script module" or a "utility module", or it can also be something in between. Script modules contain a "Pipeline script", i.e. a top-level converter exposed in the user interface. Examples:

- [pipeline-scripts](https://github.com/daisy/pipeline-scripts)
- [pipeline-mod-braille/pipeline-braille-scripts](https://github.com/daisy/pipeline-mod-braille/tree/master/pipeline-braille-scripts)

Utility modules contain common functionality that be used in scripts or other utility modules. Examples:

- [pipeline-scripts-utils](https://github.com/daisy/pipeline-scripts-utils)
- [pipeline-modules-common](https://github.com/daisy/pipeline-modules-common)
- [pipeline-mod-braille/pipeline-braille-utils](https://github.com/daisy/pipeline-mod-braille/tree/master/pipeline-braille-utils)

Modules use each other through their APIs and OSGi services. The API of a module is comprised of its public Java packages and its public resources defined in its "catalog.xml" file. OSGi services are normally implemented in private packages.

The catalog.xml file associates a unique URI to every public resource in the module. Resources can be
- XSLT
- XProc (step declarations, libraries, or Pipeline scripts which are regular step declarations annotated with a `px:script` attribute in the catalog),
- CSS
- datatype grammar files (annotated with `px:data-type` in the catalog)
- or other files.

The public URIs can then be used from other modules to "import" that particular functionality similar to the way Java packages are imported. The import mechanism is of course specific to the language in question: `xsl:include` or `xsl:import` for XSLT, `p:import` for XProc, `@import` for CSS.

An overview of the APIs and services of the Braille modules is available at http://snaekobbi.github.io/apidoc.html.



