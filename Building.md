**Table of Contents**
- [Building and unit testing individual components](#building-and-unit-testing-individual-components)
- [Building and testing the entire system including the web user interface](#building-and-testing-the-entire-system-including-the-web-user-interface)

## Building and unit testing individual components

### [pipeline-mod-braille][]
The version is declared in both `parent/pom.xml` and `bom/pom.xml` and is chosen to match the version of the next [pipeline-assembly](#pipeline-assembly).

#### Dependencies
- liblouis
- dotify
- braille-css
- braille-utils
- libhyphen

The versions of the dependencies are declared in `bom/pom.xml`.

#### Build instructions
```sh
mvn clean install
```

This will also invoke the unit tests.

### [pipeline-assembly][]
The version is declared in `pom.xml`.

#### Dependencies
- [pipeline-mod-braille](#pipeline-mod-braille)

The version of `braille-modules-bom` in `pom.xml` must match the version of [pipeline-mod-braille](#pipeline-mod-braille), and all modules and dependencies (incl. transitive) from [pipeline-mod-braille](#pipeline-mod-braille) should be included in `copy-pipeline-bundles` resp. `copy-libs-bundles`.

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
