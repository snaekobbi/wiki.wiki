This page explains how to build the various components the system is
composed of, and at the same time tries to give an idea of which
components are responsible for which functionalities.

**Table of Contents**
- [Building individual components](#building-individual-components)
  - [liblouis](#liblouis)
  - [dotify](#dotify)
  - [braille-css](#braille-css)
  - [brailleutils](#brailleutils)
  - [pipeline-mod-braille](#pipeline-mod-braille)
  - [pipeline-assembly](#pipeline-assembly)
  - [pipeline-mod-celia|dedicon|mtm|nlb|nota|sbs](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)
  - [pipeline-webui](#pipeline-webui)
- [Building the entire system including the web interface](#building-the-entire-system-including-the-web-interface)

## Building individual components

While the system as a whole makes use of several build tools
([Maven][], [Gradle][], [Autotools][], etc.), the way of connecting
the individual components is completely Maven based, which means that
upon releasing a certain component, the artifact is made available
("deployed") in an online Maven repository to any component that wants
to make use of it. Dependencies are resolved and downloaded
automatically and do not have to be copied explicitely.

Gradle is Maven compatible. Liblouis and Libhyphen are built with
Autotools, but the binary artifacts are made part of the Maven system
by packaging them into a special kind of JAR file (see
e.g. [liblouis-nar][]).

As a result of this approach, components only need to be built locally
when changes have been made to them and need to be tested or used in
other components. These development versions must be marked as
"snapshots". Although theoretically possible, it does not make a lot
of sense to rebuild artifacts that have already been released. Maven
has a rule that says versions must always be snapshots except in a
"release commit", and that no two release commits may have the same
version number. Because when under development an artifact (snapshot)
can change from one day to the other, no released versions should ever
depend on a snapshot. Snapshot dependencies between components that
live in different source repositories are also best kept to a minimum.

The various components are listed below in the order they need to be
built.

### [liblouis][liblouis/liblouis]

Liblouis is the component that implements the braille translation
codes for most of the languages, specified in so called Liblouis
translation tables.

For more information and build instructions see [liblouis/liblouis][] and
[liblouis/liblouis-nar][].

### [dotify][joeha480/dotify]

Dotify is the component that implements the Open Braille Formatting
Language [OBFL][], in other words it is our formatter. Dotify also
provides an implementation of the Swedish braille code.

For more information and build instructions see [joeha480/dotify][].

### [braille-css][snaekobbi/braille-css]

braille-css is the ANTLR based parser for
[Braille CSS][snaekobbi/braille-css-spec].

For more information and build instructions see [snaekobbi/braille-css][].

### [brailleutils][joeha480/brailleutils]

Braille Utils contains everything related to converting from and to
the Portable Embosser Format [PEF][].

For more information and build instructions see [joeha480/brailleutils][].

### [pipeline-mod-braille][daisy/pipeline-mod-braille]

pipeline-mod-braille is the component (group of Pipeline modules) that
builds on the Pipeline framework and integrates and interconnects all
the lower-level components such as [dotify](#dotify),
[liblouis](#liblouis), [braille-css](#braille-css), etc. It does not
include agency specific things (see
[below](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)).

pipeline-mod-braille is special in that it is a multi-module
project. The modules have inter-dependencies as well as external
dependencies. All modules can be built at once by invoking `mvn` from
the root directory of the project (the "aggregator"). The build order
is determined by Maven. If only a single module has changes since it
was last built, it suffices to rebuild that single module.

In order to avoid having to release *all* modules whenever a single
module is released, every module is disabled after each release (by
removing it from the aggregator), and modules are enabled again as
soon as they have changes in the code. Important is that whenever a
module is enabled and you want to use that snapshot elsewhere, you
should also update that module's version number in `bom/pom.xml`, the
so called "Bill of Materials". The purpose of the BoM is to be a
central record of the version numbers of all modules and external
dependencies that can be imported by every module and every external
project that wishes to use a braille module or the braille modules as
a whole.

The version of the braille modules as a group is declared in both
`parent/pom.xml` and `bom/pom.xml` and is chosen to match the version
of the next [pipeline-assembly](#pipeline-assembly).

#### Dependencies
- [liblouis](#liblouis)
- [dotify](#dotify)
- [braille-css](#braille-css)
- [brailleutils](#brailleutils)
- libhyphen

The versions of these external dependencies are declared in `bom/pom.xml`.

#### Build instructions
```sh
mvn clean install
```

This will also invoke the unit tests. Java 7 is recommended.

### [pipeline-assembly][daisy/pipeline-assembly]

pipeline-assembly is the build script that assembles the complete
Pipeline engine including the
[braille modules](#pipeline-mod-braille), and packages everything in a
DEB file.

The version is declared in `pom.xml`.

#### Dependencies
- [pipeline-mod-braille](#pipeline-mod-braille)

The version of `braille-modules-bom` in `pom.xml` must match the
version of [pipeline-mod-braille](#pipeline-mod-braille), and all
modules and dependencies (including transitive ones) from
[pipeline-mod-braille](#pipeline-mod-braille) should be included in
`copy-pipeline-bundles` resp. `copy-libs-bundles`.

#### Build instructions
```sh
mvn clean install -Pdeb
```

If while developing there is the need to test a component with the
[web interface](#pipeline-webui), it may be convenient to build a
"development version" of the Pipeline engine which automatically and
dynamically reloads bundles upon installing them in your local Maven
repository (with `mvn install`), allowing you to skip the step
["Building the entire system"](#building-the-entire-system-including-the-web-interface)
after each change in the component or one of its dependencies.

```sh
mvn clean package -Pdev-launcher
```

Until a certain [bug](https://github.com/daisy/pipeline-assembly/issues/92) is fixed an additional step is required: if you are on Linux run `rm target/dev-launcher/etc/*{mac,windows}*`.

Launch with:

```sh
target/dev-launcher/bin/pipeline2
```

The recommended version of Java is 7. Some problems have been experienced with Java 8.

To check if it works, go to e.g. "http://localhost:8181/ws/alive" or "http://localhost:8181/ws/scripts" in your browser.

Note that whenever you want to include a new component, the
dev-launcher needs to be rebuilt.

### pipeline-mod- [celia][snaekobbi/pipeline-mod-celia] | [dedicon][snaekobbi/pipeline-mod-dedicon] | [mtm][snaekobbi/pipeline-mod-mtm] | [nlb][snaekobbi/pipeline-mod-nlb] | [nota][snaekobbi/pipeline-mod-nota] | [sbs][snaekobbi/pipeline-mod-sbs]

These modules contain all agency specific scripts, code, CSS files,
liblouis tables, etc. that do not have a place in the main
[braille modules](#pipeline-mod-braille).

The version is declared in `pom.xml`.

#### Dependencies
- [pipeline-mod-braille](#pipeline-mod-braille)

The version of `braille-modules-parent` in `pom.xml` must match the version of [pipeline-mod-braille](#pipeline-mod-braille).

#### Build instructions
```sh
mvn clean install
```

This will also invoke the unit tests.

### [pipeline-webui][daisy/pipeline-webui]

This is the web-based user interface.

For build instructions see [Building and hacking](https://github.com/daisy/pipeline-webui/wiki/Building-and-hacking).

## Building the entire system including the web interface

### [system][snaekobbi/system]
#### Dependencies
- [pipeline-assembly](#pipeline-assembly)
- [pipeline-mod-celia](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)
- [pipeline-mod-dedicon](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)
- [pipeline-mod-mtm](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)
- [pipeline-mod-nlb](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)
- [pipeline-mod-nota](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)
- [pipeline-mod-sbs](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)
- [pipeline-webui](#pipeline-webui)

The versions of the dependencies are declared in `roles/test-server/vars/debs.yml`.

#### Build instructions
To install the system locally (on a Linux machine):
```sh
make
ansible-playbook test-server.yml -l local
```

To install the system on a Vagrant test VM:
```sh
vagrant up
make
ansible-playbook test-server.yml -l vagrant-test-server
```


[snaekobbi/system]: https://github.com/snaekobbi/system
[liblouis/liblouis]: https://github.com/liblouis/liblouis
[liblouis/liblouis-nar]: https://github.com/liblouis/liblouis-nar
[joeha480/dotify]: https://github.com/joeha480/dotify
[snaekobbi/braille-css]: https://github.com/snaekobbi/braille-css
[joeha480/brailleutils]: https://github.com/joeha480/brailleutils
[daisy/pipeline-mod-braille]: https://github.com/daisy/pipeline-mod-braille
[daisy/pipeline-assembly]: https://github.com/daisy/pipeline-assembly
[daisy/pipeline-webui]: https://github.com/daisy/pipeline-webui
[snaekobbi/pipeline-mod-celia]: https://github.com/snaekobbi/pipeline-mod-celia
[snaekobbi/pipeline-mod-dedicon]: https://github.com/snaekobbi/pipeline-mod-dedicon
[snaekobbi/pipeline-mod-mtm]: https://github.com/snaekobbi/pipeline-mod-mtm
[snaekobbi/pipeline-mod-nlb]: https://github.com/snaekobbi/pipeline-mod-nlb
[snaekobbi/pipeline-mod-nota]: https://github.com/snaekobbi/pipeline-mod-nota
[snaekobbi/pipeline-mod-sbs]: https://github.com/snaekobbi/pipeline-mod-sbs
[snaekobbi/braille-css-spec]: http://snaekobbi.github.io/braille-css-spec
[obfl]: http://files.pef-format.org/drafts/obfl/obfl-specification.html
[pef]: http://files.pef-format.org/specifications/pef-2008-1/pef-specification.html
[Maven]: https://en.wikipedia.org/wiki/Apache_Maven
[Gradle]: https://en.wikipedia.org/wiki/Gradle
[Autotools]: https://en.wikipedia.org/wiki/GNU_build_system
