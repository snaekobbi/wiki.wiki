On this page we will collect requirements regarding configuration.

## Types of configuration

There are currently four ways of configuring the system, all of which are combined in the main DTBook to PEF script:

1. through script options
2. through CSS style sheets embedded in the input XML
3. through metadata in the input XML referencing CSS style sheets (`link` elements)
4. through CSS style sheets supplied as separate input files and somehow referenced, e.g. with options (1.) or with `link` elements (3.)

A fifth way, which is related to (3.) but not implemented in any scripts yet, could be to put other kinds of metadata in the input XML.

In addition to these types of configuration there can be templates, which are just a collection of options and input files. In other words, templates can include type (1.) and (4.) configurations. Templates can be best thought of as either
- a single option replacing/hiding all other script options and CSS file uploads, or
- a way of pre-filling options and pre-uploading CSS files.

Different types of configuration have different advantages and support different types of usage.

- Options have the benefit that they can be presented nicely in the user interface and they can be made understandable by the average user. It is less likely that the user interface will deal with presenting CSS in a way that the average user can understand and edit it.
- CSS has the benefit of expressiveness. Very fine-grained configurations can be made, endless combinations are possible which could never be achieved with a list of options. Transcribers can basically personalize their books.
- Style sheets embedded in XML and metadata in XML have the benefit of being able to store per-book configurations together with the book, so that it can be easily converted on demand.
- Templates have the benefit of simplicity and uniformity. 

Combinations are of course possible. For example, using templates for selecting a base of options from which to start and adding smaller configuration changes. When combining CSS and options we must be careful with creating different ways of doing the same thing, and configuration that can contradict each other.

## Current situation

The main DTBook to PEF script has the following options: 
- `transform`: for selecting a transformer based on a list of features (this is just a simple string input field at the moment).
- `stylesheet`: for selecting a list of style sheets to be applied, some of which may be supplied as input files by the user.

The MTM script currently has no CSS support and only uses options.

## Information about the agencies' current systems

In this section we will make a comparison of the current systems' configuration possibilities. We can use it as a starting point for the configuration requirements for this system (next section).

<table>
            <thead>
                <tr>
                    <th rowspan="2">Configuration</th>
                    <th colspan="6">Values</th>
                </tr>
                <tr>
                    <th>Celia</th>
                    <th>Dedicon</th>
                    <th>MTM</th>
                    <th>NLB</th>
                    <th>Nota</th>
                    <th>SBS</th>
                </tr>
            </thead>
            <tr>
                <th colspan="7">page layout</th>
            </tr>
            <tr>
                <th>page width</th>
                <td></td>
                <td>number</td>
                <td></td>
                <td></td>
                <td></td>
                <td>number</td>
            </tr>
            <tr>
                <th>page height</th>
                <td></td>
                <td>number</td>
                <td></td>
                <td></td>
                <td></td>
                <td>number</td>
            </tr>
            <tr>
                <th>left margin</th>
                <td></td>
                <td>number</td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>duplex</th>
                <td></td>
                <td>enable/disable</td>
                <td>enable/disable</td>
                <td>enable/disable</td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th colspan="7">headers/footers</th>
            </tr>
            <tr>
                <th>levels in footer</th>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td>[0-6]</td>
            </tr>
            <tr>
                <th colspan="7">translation/formatting of text</th>
            </tr>
            <tr>
                <th>contraction grade</th>
                <td></td>
                <td></td>
                <td></td>
                <td>[0-2]</td>
                <td>fuldtekst, stor forkortelse, lille forkortelse</td>
                <td>[0-2]</td>
            </tr>
            <tr>
                <th>hyphenation</th>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
                <td></td>
                <td>enable/disable</td>
            </tr>
            <tr>
                <th>line spacing</th>
                <td></td>
                <td>single/double</td>
                <td></td>
                <td>single/double</td>
                <td>single/double</td>
                <td></td>
            </tr>
            <tr>
                <th>tab width</th>
                <td></td>
                <td>number</td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>languages</th>
                <td></td>
                <td></td>
                <td>values in list</td>
                <td></td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>capital letters</th>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
            </tr>
            <tr>
                <th>accented letters</th>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td>all detailed, all reduced, only Swiss detailed</td>
            </tr>
            <tr>
                <th>polite forms</th>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
            </tr>
            <tr>
                <th>downshift ordinal numbers</th>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
            </tr>
            <tr>
                <th colspan="7">block elements</th>
            </tr>
            <tr>
                <th>process captions</th>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>process images</th>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>process image groups</th>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>process line groups</th>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th colspan="7">inline elements</th>
            </tr>
            <tr>
                <th>interpret emphasis as strong</th>
                <td></td>
                <td></td>
                <td>enable/disable</td>
                <td>enable/disable</td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>process note references</th>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th colspan="7">braille page numbers</th>
            </tr>
            <tr>
                <th>show braille page numbers</th>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
                <td>enable/disable</td>
                <td></td>
            </tr>
            <tr>
                <th colspan="7">print page numbers</th>
            </tr>
            <tr>
                <th>show print page numbers</th>
                <td></td>
                <td>enable/disable</td>
                <td>enable/disable</td>
                <td>enable/disable</td>
                <td>enable/disable</td>
                <td>enable/disable</td>
            </tr>
            <tr>
                <th>force braille page break</th>
                <td></td>
                <td>enable/disable</td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th colspan="7">table of contents</th>
            </tr>
            <tr>
                <th>generate TOC</th>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
                <td>enable/disable</td>
                <td></td>
            </tr>
            <tr>
                <th>TOC depth</th>
                <td></td>
                <td>[1-6]</td>
                <td></td>
                <td>[1-6]</td>
                <td>[1-6]</td>
                <td>[0-6]</td>
            </tr>
            <tr>
                <th colspan="7">generated content</th>
            </tr>
            <tr>
                <th>ignore document title</th>
                <td></td>
                <td>enable/disable</td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>include symbols list</th>
                <td></td>
                <td>enable/disable</td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>choice of colophon</th>
                <td></td>
                <td>?</td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th colspan="7">placement of content</th>
            </tr>
            <tr>
                <th>footnotes placement</th>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td>standard, end of volume, end of level 1, end of level 2, end of level 3, end of level 4</td>
            </tr>
            <tr>
                <th>colophon/metadata placement</th>
                <td></td>
                <td></td>
                <td>start/end of book</td>
                <td></td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>rear cover placement</th>
                <td></td>
                <td></td>
                <td>start/end of book</td>
                <td></td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th colspan="7">volumes</th>
            </tr>
            <tr>
                <th>pages</th>
                <td></td>
                <td>number</td>
                <td></td>
                <td>[0-100]</td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>max. pages</th>
                <td></td>
                <td></td>
                <td></td>
                <td>[0-100]</td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>min. pages</th>
                <td></td>
                <td></td>
                <td></td>
                <td>[0-100]</td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th>volume-level TOC</th>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <th colspan="7">miscellaneous</th>
            </tr>
            <tr>
                <th>SBSForm macros</th>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td></td>
                <td>enable/disable</td>
            </tr>
        </table>

<table>
<thead>
<tr>
<th rowspan="2">Configuration</th>
<th colspan="3">Related to</th>
<th rowspan="2">CSS support</th>
</tr>
<tr>
<th>output medium</th>
<th>transformation</th>
<th>other</th>
</tr>
</thead>
<tr>
<td>foo</td>
<td></td>
<td>x</td>
<td></td>
<td>x</td>
</tr>
</table>

## Requirements

In this section we will collect the configuration requirements for the system.

In a first step we define _what_ needs to be configurable, for each agency individually. Then we try to find out _how_ things need to be configured, and what the typical use cases of each agency are. Each agency will have its preferred way of interacting with the system, ranging from very automatic to very manual/customized. Finally we try to combine all these requirements and figure out how to implement it, using a combination of options, CSS, metadata and templates. Depending on how different the requirements are, we may end up with one script for all, several agency-specific scripts based on one master script, or several independent scripts.
