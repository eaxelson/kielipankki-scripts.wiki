# Finlex

## The data

Fetch packages from [Semantic Finlex download pages](http://data.finlex.fi/#/en/download) (under 'Original XML files as ZIP'):

  * Original statutes (CC-BY): asd-fi.zip and asd-sv.zip
  * Judgments of the Supreme Court (CC-BY): kko-fi.zip and kko-sv.zip
  * Judgments of the Supreme Administrative Court (CC-BY): kho-fi.zip and kho-sv.zip

You can unzip them in the same directory. Original statutes are under folder *asd*, judgements of the Supreme Court under *kko* and judgements of the Supreme Administrative Court under *kho*. The document naming scheme is `[asd|kko|kho]/[fi|sv]/{YEAR}/[asd|kko|kho]{YEAR}{DOCUMENT_NUMBER}.xml`.

For each original statute, there exist a Finnish version under *asd/fi* and a Swedish version under *asd/sv*, with the exception of a couple of documents. Swedish documents start from year 1920 and after that there are also some files only in Finnish or Swedish, for example small textual changes made to statutes only in one language. For court judgements, there is a full document in the language that was used in court (most often Finnish) and a short summary in the other official language (most often Swedish).

There are some inconsistencies that are documented below. All these cases are taken care in a [preprocessing script](https://github.com/eaxelson/kielipankki-scripts/blob/master/finlex/finlex-rename-files.sh) that renames some files.

For some reason, there are some documents under `kko/fi` that contain a summary in Finnish as well as the original text in Swedish. As the full original text is also under `kko/sv`, it can be omitted from these files leaving just the Finnish abstract. Now the files are renamed to *.xml.swedish and effectively left out.

There is also one empty Finnish file (*asd/fi/1994/asd19940635.xml*) but the Swedish equivalent exists (*asd/sv/1994/asd19940635.xml*). It is renamed to *asd/fi/1994/asd19940635.xml.empty*, effectively leaving it out.

For asd/fi documents older than 1906, there are two files that are equivalent, e.g. asd17340001000.xml and     asd17340001.xml. They are renamed to *.xml.duplicate. Also: asd/fi/1906/asd19070006001.xml is in wrong directory.

There are also files that do not pass the parallel scripts and are renamed to *.xml.error (TODO: fix the scripts):

| *file* | *explanation* |
| ------ | ------------- |
| fi/asd19920123.xml | many xml tags on one line |
| sv/asd19921607.xml | many xml tags on one line |
| fi/asd19960460.xml | many xml tags on one line |
| fi/asd19960477.xml | many xml tags on one line |

There are also some documents that contain strangely ocr'd(?) characters, typos in tags (typos in text would require way too much work, so they are left as such), missing date tags, inconsistent use of different hyphen/dash characters, etc. There are preprocessing scripts for these cases too that are described below.


## Preprocessing

First, run the [preprocessing script](https://github.com/eaxelson/kielipankki-scripts/blob/master/finlex/finlex-rename-files.sh) that renames some files as described above.

(Not needed: Then, run iconv for all xml files.)

Check that there are no non-printable characters (note: use `perl -C` and `grep -P '\x{2015}'` with unicode). The following script (replace `cut` with `perl -C -pe 's/[^\:]+\:[^\:]+\:(.*)/\1/;'` if cut doesn't handle multibyte characters right)

<nowiki>
    
    grep -P -n "[\x00-\x08]|[\x0E-\x1f]|[\x7f-\x9f]" asd/fi/*/*.xml > asd-fi-nonprintable.txt
    # etc...
    grep -P -n -o "[\x00-\x08]|[\x0E-\x1f]|[\x7f-\x9f]" *nonprintable.txt | cut -f 3 -d ':' | sort | uniq -c | sort -nr > nonprintables.txt
    
</nowiki>

reveals that we have following kinds of non-printable characters:

<nowiki>
    
    77 <U+0082>  # replace with "é": sed 's/\xc2\x82/é/g'
    52 <U+0096>  # all can be replaced with "-" or " - ", after Â replace together with '-', after Ã together with "Ö": sed 's/Ã\xc2\x96/Ö/g; s/Â\xc2\x96/-/g; s/\xc2\x96/-/g'
    33 <U+0092>  # all can be replaced with "'": sed "s/\xc2\x92/'/g"
     9 <U+008F>  # can be replaced with "Å" (and removed before "Å"): sed 's/\xc2\x8fÅ/Å/g; s/\xc2\x8f/Å/g'
     4 <U+0094>  # miscellaneous, just remove: sed 's/\xc2\x94//g'
     4 <U+0091>  # can be replaced with "'": sed "s/\xc2\x91/'/g"
     2 <U+008E>  # replace with "Ä": sed 's/\xc2\x8e/Ä/g'
     1 <U+0097>  # followed by Â, both together can be replaced with " - " or "-": sed 's/Â\xc2\x97/-/g'
     1 <U+0085>  # replace with "à": sed 's/\xc2\x85/à/g'
        
</nowiki>

All the above cases can be handled with a [script](https://github.com/eaxelson/kielipankki-scripts/blob/master/finlex/finlex-fix-nonprintable-characters.sh).

Check format (UTF-8) of files with a [script](https://github.com/eaxelson/kielipankki-scripts/blob/master/finlex/finlex-check-utf8.sh). For some reason, kho/fi/2017/kho201700152.xml gives some strange results but compiles fine.

(Is this needed? Check XML validity, can be slow for all the files: `python -c "import sys, xml.dom.minidom as d; d.parse(sys.argv[1])" FILE`).

(Is this needed? Take care that the date can be extracted from asd documents:

<nowiki>
    
    for dir in "asd/fi" "asd/sv" ;
    do
        echo ; echo "Checking directory "$dir" for dates:" ; echo ;
        echo "No date given in files:" ; echo ;
        grep -m 1 -c "laadintaPvm" $dir/*/*.xml | grep -v ':1' ;
        echo ; echo "Cannot extract date from files:" ; echo ;
        grep -m 1 "laadintaPvm" $dir/*/*.xml | egrep -v 'laadintaPvm="[0-9]{4}\-[0-9]{2}\-[0-9]{2}"' ;
        echo ;
    done
    
</nowiki>

and court documents:

<nowiki>
    
    for dir in "kko/fi" "kko/sv" "kho/fi" "kho/sv" ;
    do
        echo ; echo "Checking directory "$dir" for dates:" ; echo ;
        echo "No date given in files:" ; echo ;
        grep -m 1 -c "dcterms:issued" $dir/*/*.xml | grep -v ':1' ;
        echo ; echo "Cannot extract date from files:" ; echo ;
        grep -m 1 "dcterms:issued" $dir/*/*.xml | egrep -v 'dcterms:issued pvm="[0-9]{8}"' | egrep -v 'dcterms:issued>[0-9]{4}\-[0-9]{2}\-[0-9]{2}<' ;
        echo ;
    done

</nowiki>

fix the dates or) leave them as such. Scripts will just set the date from first to last day of the given year if date cannot be extracted from xml file.

Further [preprocess](https://github.com/eaxelson/kielipankki-scripts/blob/master/finlex/finlex-fix-spaces-etc.sh) the files. This can be slow if there are many files to process.

Check that the files are valid vrt with _vrt-validate_ (available at https://github.com/CSCfi/Kielipankki-konversio/blob/master/vrt-tools/vrt-validate if you have the rights).

## Extracting the text, adding link elements, lemmatization, handling punctuation, adding VRT tags etc.

For statutes (asd), use [these scripts](https://github.com/eaxelson/kielipankki-scripts/tree/master/finlex/parallel-statutes). For court decisions (kko and kho), use [these scripts](https://github.com/eaxelson/kielipankki-scripts/tree/master/finlex/court-decisions).

TODO: There are some problems with generating the urls. The Swedish ones seem not to work at all, and there are e.g. years 1906, 1917 and 1918 that do not work form Finnish ones.

## Analyzing the text

Zip the vrt files, copy them to taito-shell under /proj/clarin/vrt-in and ask them to be analyzed.

OR

Fetch the scripts from CSC's [github repo](https://github.com/CSCfi/Kielipankki-konversio), copy the relevant dependecies from CSC's taito-shell, and analyze the vrt files.

### Finnish

<nowiki>
    
    bin/vrt-pack INDIR --out data
    for file in data/*/*.vrf; do bin/vrt-name --in-place --position 1=word $file; done
    for file in data/*/*.vrf; do echo $file && bin/TDPipe $file > log ; done
    bin/vrt-unpack data --out OUTDIR --vrf vrf.Dparse

</nowiki>

Remove `marmot.{in,pos,feat}` with `vrt-drop --dots`. Or use
`vrt-keep` (give the attributes that will be preserved in the correct order).

CoNLL-2009 names to Korp: `vrt-rename -m feat=msd -m id=ref -m head=dephead -m rel=deprel`

Attributes `lemmacomp` and `lex` are added later in korp scripts.

### Swedish

<nowiki>

    for file in data/*/*.vrf; do echo $file && ./vrt-sparv-huntag $file | ./vrt-sparv-swemalt | ./vrt-sparv-cstlemma -o `echo $file | perl -pe 's/\.vrf/\.parsed\.vrf/;'` > log; done
    bin/vrt-sparv-huntag
    bin/vrt-sparv-swemalt
    # todo: add lemmas and separate pos from msd tag
    ...
    
</nowiki>

## Generating the corpora

The corpus configurations are currently located in a [separate branch](https://github.com/CSCfi/korp-frontend/tree/finlex-parallel) on [Kielipankki's korp-fronted github repo](https://github.com/CSCfi/korp-frontend), visible at the moment at a [korp test instance](https://korp.csc.fi/test-finlex-par/). We'll probably update the corpora twice a year: in the beginning of year so that all documents from the preceding year will be included, and in summer or early autumn so that all documents from January to June of the current year will be included.

### Statutes (asd_fi, asd_par_fi, asd_sv, asd_par_sv)

For statutes corpora: asd_fi will contain all *.xml files in asd/fi/; asd_sv will contain all *.xml files in asd/sv. For parallel statutes corpora: asd_par_fi and asd_par_sv will contain all *.xml files that exist both in asd/fi/ and asd/sv. The scripts to find out missing files:

<nowiki>
    
    for file in asd/fi/*/*.xml; do ls `echo $file | perl -pe 's/fi/sv/;'`; done 2> only-fi.log > /dev/null
    for file in asd/sv/*/*.xml; do ls `echo $file | perl -pe 's/sv/fi/;'`; done 2> only-sv.log > /dev/null
    # perl -pe "s/ls: cannot access '//; s/': No such file or directory//; s/fi/FI/; s/sv/fi/; s/FI/sv/;"
    
</nowiki>

Seems that there are [153 statutes](https://github.com/eaxelson/kielipankki-scripts/blob/master/finlex/parallel-statutes/only-sv-statutes.txt) only in Swedish and [584 statutes](https://github.com/eaxelson/kielipankki-scripts/blob/master/finlex/parallel-statutes/only-fi-statutes.txt) only in Finnish. These are included in asd_fi and asd_sv but must be left out from asd_par_fi and asd_par_sv.

<nowiki>
    
    cp -R asd asd_par
    # todo: for saving space, delete files other than *.vrt
    # delete statute vrt files that are only in one language 
    for file in `cat only-fi-statutes.txt only-sv-statutes.txt`; do echo $file | perl -pe 's/\.xml/\.vrt/; s/asd/rm asd_par/;'; done | sh
    
</nowiki>

Parallel corpora (asd_par_fi, asd_par_sv) are compiled with [this script](https://github.com/eaxelson/kielipankki-scripts/blob/master/finlex/parallel-statutes/generate-asd-par-on-taito.sh). Ordinary corpora (asd_fi, asd_sv) are compiled with [this script](https://github.com/eaxelson/kielipankki-scripts/blob/master/finlex/parallel-statutes/generate-asd-on-taito.sh). TODO: support analyzed format.

### Court decisions (kko_fi, kho_fi, kko_sv, kho_sv)

The corpora are compiled with [this script](https://github.com/eaxelson/kielipankki-scripts/blob/master/finlex/court-decisions/generate-kko-and-kho-on-taito.sh). TODO: support analyzed format.



