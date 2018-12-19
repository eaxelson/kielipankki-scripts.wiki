# Proposition for resources that will be offered at Kielipankki download pages

Do we want the resources visible in Kielipankki [resources list](https://www.kielipankki.fi/aineistot/)?

## Morphologies

Fresh versions of morphology packages will be offered at Kielipankki [download pages](https://korp.csc.fi/download/). The Finnish morphology is probably the only one that will be updated. The scripts for making the packages are available at [Github](https://github.com/hfst/hfst/tree/master/scripts/make-installable-morphology).

### Directory structure:

<nowiki>
    
    hfst-morphologies/  # Metashare article "Morphologies for HFST" "hfst-morphologies"
        fi/  # Metashare article "HFST Finnish morphology" "hfst-finnish-morphology"
            v2017-12-29/  # or just include the release date to package name
                hfst-finnish-morphology.zip
        sv/  # Metashare article "HFST Swedish morphology" "hfst-swedish-morphology"
            hfst-swedish-morphology.zip
        en/  # Metashare article "HFST English morphology" "hfst-english-morphology"
            hfst-english-morphology.zip
        test/  # Metashare article "HFST test morphologies for various languages" "hfst-test-morphologies"
               # + separate articles for each zip package?   
            hfst-french-morphology.zip
            hfst-german-morphology.zip
            hfst-italian-morphology.zip
            hfst-turkish-morphology.zip
            (hfst-sami-morphology.zip)
            (hfst-erzya-morphology.zip)
            (hfst-greenlandic-morphology.zip)
            (...)
    
</nowiki>

IPR holder? Contact person (how to create them in META-SHARE)? Restricted use?

### LICENCES

#### English (GPL 2 + BNC End User Licence):

"GNU GENERAL PUBLIC LICENSE Version 2, June 1991" + BNC expansion "BNC End User Licence" (http://www.natcorp.ox.ac.uk/docs/licence.html)

License HFST package as Apache? (Check if this is ok.)

#### Turkish (copyright notice included):

trmorph:

<nowiki>
    
    Copyright (c) 2011-2015 Çağrı Çöltekin <cagri@coltekin.net>
    
    Permission is hereby granted, free of charge, to any person obtaining a
    copy of this software and associated documentation files (the "Software"),
    to deal in the Software without restriction, including without limitation
    the rights to use, copy, modify, merge, publish, distribute, sublicense,
    and/or sell copies of the Software, and to permit persons to whom the
    Software is furnished to do so, subject to the following conditions:
    
    The above copyright notice and this permission notice shall be included in
    all copies or substantial portions of the Software.
    
    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
    FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
    DEALINGS IN THE SOFTWARE."
    
</nowiki>

#### Swedish (CC-SA 1.0):

"It is based on Den stora svenska ordlistan (copyright (c) 2003 Tom Westerberg) and is distributed under the Creative Commons ShareAlike 1.0 license, which is included in the archive and can be found at http://creativecommons.org/licenses/sa/1.0/legalcode"

#### German (CC-BY-SA-NC 3.0 ?):

"Morphisto is a morphological analyzer and generator for German wordforms. The basis of Morphisto is the open-source SMOR morphology for the German language developed by the University of Stuttgart (GPL v2) for which a free lexicon is provided under the Creative Commons 3.0 BY-SA Non-Commercial license."

Licence the German morphology as CC 3.0 BY-SA-NC?

#### Italian (LGPL 2.1):

morph-it: "GNU LESSER GENERAL PUBLIC LICENSE Version 2.1, February 1999"

#### Finnish (GPL 3):

OMorFi: "GNU GENERAL PUBLIC LICENSE Version 3, 29 June 2007"

#### French (citation needed):

Morphalou: You must cite "Romary L., Salmon-Alt S., Francopoulo G. (2004). Standards going concrete: from LMF to Morphalou. Workshop on Electronic Dictionaries, Coling 2004, Geneva, Switzerland. as well as the hosting site www.cnrtl.fr/lexiques/morphalou/ (ATILF / Nancy Université - CNRS)"

#### Giellatekno (dual license CC-BY-SA/GPL)

"All our resources, infrastructure and linguistic content alike, are available under dual licenses, CC-by-SA and GPL. You may thus take whatever resource you find useful with you and go, as long as you refer to us when you use it."

### Descriptions for directories:

| directory | description |
| --------- | ----------- |
| hfst-morphologies | |
| hfst-morphologies/fi/ | |
| hfst-morphologies/sv/ | |
| hfst-morphologies/en/ | |
| hfst-morphologies/test/ | |

No separate articles for different releases of Finnish morphology. Edit META-SHARE and make change log visible instead.

### Readme files (readme.txt) in directories:

| directory | readme.txt |
| --------- | ----------- |
| hfst-morphologies | Morphology packages for HFST containing binary transducers as well as installable scripts for performing morphological analysis and generation. Newest version of HFST command line tools (insert minimum version number here) is required. |
| hfst-morphologies/fi | Finnish morphology based on OMorFi (insert link here). The package contains binary transducers and an installable script for performing morphological analysis and generation. Licensed under GPL 3.0. |
| hfst-morphologies/sv | Swedish morphology based on Den stora svenska ordlistan (copyright (c) 2003 Tom Westerberg) (insert link here). The package contains binary transducers and an installable script for performing morphological analysis and generation. Licensed under CC-SA 1.0. |
| hfst-morphologies/en | English morphology based on WordNet 2.0 (insert link here) and British National Corpus (BNC) (insert link here). The package contains binary transducers and an installable script for performing morphological analysis and generation. WordNet is licensed as GPL 2.0 and BNC with "BNC End User Licence" (http://www.natcorp.ox.ac.uk/docs/licence.html). |
| hfst-morphologies/test | Test morphologies for various languages. Each package contains binary transducers and an installable script for performing morphological analysis and generation. Licenses vary and are indicated in README/LICENSE files in packages. |


### Todo: other morphologies

E.g. Erzya, Greenlandic, Sámi languages developed at Giellatekno. Maybe easiest to extract them from [Apertium packages](http://apertium.projectjj.com/win32/nightly/data.php) and offer a stable release e.g. once a year under `hfst/morphologies/test`? Do we want to offer all languages?

## Todo: spellers

Directory [resouces/spell-transducers](https://sourceforge.net/projects/hfst/files/resources/spell-transducers/) has old versions of spelling transducers. They have not been updated for a long time and are currently available via [voikko](https://github.com/voikko/corevoikko/tree/master/libvoikko) and [giellatekno](http://giellatekno.uit.no/doc/tools/docu-svn-user.html) (`https://gtsvn.uit.no/langtech/trunk/langs/LANG/tools/spellcheckers/fstbased/desktop/hfst`). See also [Divvun pages](http://divvun.no/korrektur/otherapps.html). Probably extract them from Apertium [nightly builds](http://apertium.projectjj.com/spellers/nightly/).

They could be offered at `hfst/spellers` (or `hfst/spellers/test`). Do we want to offer all languages?

## Future work: hyphenators

Directory [resources/hyphenation-transducers](https://sourceforge.net/projects/hfst/files/resources/hyphenation-transducers/) contains `hyph-utf8-hfst.2010-04-23.tar.gz` (last updated 2010-04-23, size 627.2 MB). The package has HFST hyphenation transducers for over 40 languages transformed automatically from TeX CTAN distribution’s [hyphenation rulesets](http://tug.org/tex-hyphen/#introduction). Some of the transducers do nothing, some are really big (Norwegian one is almost 1 GB). It seems that maybe a couple of them actually work. And they need their input word by word and do not recognize capital letters.

They could be offered at `hfst/hyphenators` (or `hfst/hyphenators/test`).

## Future work: tokenizers

A Finnish tokenizer [is being developed](https://github.com/hfst/hfst/tree/master/scripts/tokenization/omorfi-tokenize). It could be offered as `finnish-tokenize` script at Kielipankki. We would also need at least swedish-tokenize and english-tokenize. There are maybe already tokenization resources available, so they do not need to implemented from scratch?

They could be offered at `hfst/tokenizers` (or `hfst/tokenizers/test`).

## finnish-analyze.sh

### Description:

"The tool is available in Kielipankki - The Language Bank of Finland (application server taito-shell.csc.fi). finnish-analyze.sh is a script you can use for analyzing Finnish texts morphologically using the FinnTreeBank 3 format.

Instructions for applying for access rights to the application server: https://www.kielipankki.fi/tuki/kayttooikeudet/

finnish-analyze.sh is based on the same lexicon as omorfi-analyze.sh, but the tags it produces are partly slightly different from the ones produced by the latter. "

### Resource short name, URL: none

### Identifier

http://urn.fi/urn:nbn:fi:lb-2015050903

### Distribution

Available - Restricted Use, licenses: Under Negotiation

### Contact person: none

### 