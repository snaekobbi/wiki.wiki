**Table of Contents**
- [Building and unit testing individual components](#building-and-unit-testing-individual-components)
- [Building and testing the entire system including the web user interface](#building-and-testing-the-entire-system-including-the-web-user-interface)

## Building and unit testing individual components

While the system as a whole makes use of several build tools
([Maven](https://en.wikipedia.org/wiki/Apache_Maven),
[Gradle](https://en.wikipedia.org/wiki/Gradle),
[Autotools](https://en.wikipedia.org/wiki/GNU_build_system), etc.),
the way of connecting the individual components is completely Maven
based, which means that upon releasing a certain component, the
artifact is made available ("deployed") in an online Maven repository
to any component that wants to make use of it. Dependencies are
resolved and downloaded automatically and do not have to be copied
explicitely.

Gradle is Maven compatible. Liblouis and Libhyphen are built with
Autotools, but the binary artifacts are made part of the Maven system
by packaging them into a special kind of JAR file (see
e.g. [liblouis-nar](https://github.com/liblouis/liblouis-nar)).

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

The components below are listed in the order they need to be built.

### [pipeline-mod-braille][]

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
so called "**B**ill **o**f **M**aterials". The purpose of the BoM is
to be a central record of the version numbers of all modules and
external dependencies that can be imported by every module and every
external project that wishes to use a braille module or the braille
modules as a whole.

The version of the braille modules as a group is declared in both
`parent/pom.xml` and `bom/pom.xml` and is chosen to match the version
of the next [pipeline-assembly](#pipeline-assembly).

#### Dependencies
- liblouis
- dotify
- braille-css
- braille-utils
- libhyphen

The versions of these external dependencies are declared in `bom/pom.xml`.

#### Build instructions
```sh
mvn clean install
```

This will also invoke the unit tests.

### [pipeline-assembly][]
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

### pipeline-mod- [celia][pipeline-mod-celia] | [dedicon][pipeline-mod-dedicon] | [mtm][pipeline-mod-mtm] | [nlb][pipeline-mod-nlb] | [nota][pipeline-mod-nota] | [sbs][pipeline-mod-sbs]
The version is declared in `pom.xml`.

#### Dependencies
- [pipeline-mod-braille](#pipeline-mod-braille)

The version of `braille-modules-parent` in `pom.xml` must match the version of [pipeline-mod-braille](#pipeline-mod-braille).

#### Build instructions
```sh
mvn clean install
```

This will also invoke the unit tests.

## Building and testing the entire system including the web user interface

### [system][]
#### Dependencies
- [pipeline-assembly](#pipeline-assembly)
- [pipeline-mod-celia](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)
- [pipeline-mod-dedicon](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)
- [pipeline-mod-mtm](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)
- [pipeline-mod-nlb](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)
- [pipeline-mod-nota](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)
- [pipeline-mod-sbs](#pipeline-mod--celia--dedicon--mtm--nlb--nota--sbs)

The versions of the dependencies are declared in `roles/test-server/vars/debs.yml`.

### Build instructions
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

[system]: https://github.com/snaekobbi/system
[pipeline-mod-braille]: https://github.com/daisy/pipeline-mod-braille
[pipeline-assembly]: https://github.com/daisy/pipeline-assembly
[pipeline-mod-celia]: https://github.com/snaekobbi/pipeline-mod-celia
[pipeline-mod-dedicon]: https://github.com/snaekobbi/pipeline-mod-dedicon
[pipeline-mod-mtm]: https://github.com/snaekobbi/pipeline-mod-mtm
[pipeline-mod-nlb]: https://github.com/snaekobbi/pipeline-mod-nlb
[pipeline-mod-nota]: https://github.com/snaekobbi/pipeline-mod-nota
[pipeline-mod-sbs]: https://github.com/snaekobbi/pipeline-mod-sbs
