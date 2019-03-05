# Eduskunta (parliament of Finland) video/text corpus

A test instance is located on [Github](https://github.com/CSCfi/korp-frontend/tree/eduskunta) and visible on [Korp]( https://korp.csc.fi/test-eduskunta/#?corpus=eduskunta_test). Compile it for Korp on taito-shell with:

<nowiki>
    
    PATH=$PATH:/proj/clarin/korp/cwb/bin:/proj/clarin/korp/scripts
    korp-make --force --corpus-root="/proj/clarin/korp/corpora" --input-attributes="ref lemma lemmacomp pos msd dephead deprel nertag lex/" --log-file=log --verbose eduskunta_test SOURCEFILE.vrt
    
</nowiki>

Set published date:

<nowiki>
    
    for file in */*/*.txt; do expr=`echo $file | perl -pe 's/.*\/(.*)\/.*/\1/g;'` && subst=`grep -m 1 $expr all-info.txt | cut -f4` && echo "perl -i -pe 's/{PUBLISHED_DATE_AND_TIME}/"$subst"/;'" $file; done | sh
    
</nowiki>

Rename Poytakirja files (else LAT will name them Poytakirja_001, 002 etc.):

<nowiki>
    
    for file in */*/Poytakirja.html; do session=`echo $file | perl -pe 's/.*\/(.*)\/.*/\1/g;'` && prefix=`echo $file | perl -pe 's/(.*)\/Poytakirja\.html/\1/g;'` && echo mv $file $prefix/Poytakirja-$session.html; done | sh
    for file in */*.imdi; do perl -i -pe 's/([0-9]{4}-[0-9]{2}-[0-9]{2})\/Poytakirja\.html/\1\/Poytakirja-\1.html/g;' $file; done
    
</nowiki>

[Sessions](https://github.com/eaxelson/fin-clarin-misc/blob/master/eduskunta/smallenoughsessions) that pass the size limit of Lamus. [Sessions](https://github.com/eaxelson/fin-clarin-misc/blob/master/eduskunta/toobigsessions) that are too big.

## The material

Directory Eduskunta_eaf (copied from Martin) contains eaf annotation files for most plenary sessions between fall 2008 and spring 2016. In each directory `[kevat-YYYY|syksy-YYYY]/YYYY-MM-DD`, there is an eaf file `[kevat-YYYY|syksy-YYYY]/YYYY-MM-DD/YYYY-MM-DD.eaf` that contains annotation for a given plenary session. The naming scheme is YYYY-MM-DD where YYYY is the year, MM the month and DD the day of the plenary session (it seems that if there are several sessions on the same day, there is an eaf file only for the first session of that day).

The mp4 video files of plenary sessions are located under directory `/proj/clarin/eduskunta` on taito-shell. They have been copied from Parliament pages and their resolution has been lowered for LAT. Each eaf file in directory Eduskunta_eaf has the corresponding mp4 file specified in the MEDIA_URL attribute.

Todo: Seems that 2009-syksy/2009-12-16/2009-12-16.eaf and 2014-syksy/2014-10-21/2014-10-21.eaf contain no annotation.

## Copy (link) video files and point to them from eaf files

We go through every session directory and grep the corresponding mp4 video filename from MEDIA_URL field. Then we make a symbolic link named YYYY-MM-DD.mp4 in the session directory that will point to the mp4 video in /proj/clarin/eduskunta. We also set the RELATIVE_MEDIA_URL field in the eaf file so that it will point to the mp4 file that will be uploaded to LAT (todo: seems that the full url to mp4 file must be specified so that LAT finds it, e.g. `MEDIA_URL="https://lat.csc.fi/corpora/Public/eduskunta/2015-syksy/Media/2015-12-15.mp4" RELATIVE_MEDIA_URL=""`):

<nowiki>
    
    for file in 2008-syksy/*/*.eaf; do session=`echo $file | perl -pe 's/[^\/]+\/[^\/]+\/([^\.]+)\..*/\1/;'` && perl -pi -e 's/MEDIA_URL=""/MEDIA_URL="https:\/\/lat.csc.fi\/corpora\/Public\/eduskunta\/2008-syksy\/Media\/'$session'.mp4"/ if $. == 4' $file ; done
    
    perl -pe 's/(annex_link=").*Media\/(.*)"/\1nodeid=\2"/;'
    
</nowiki>

<nowiki>
    
    # Get mp4 file (located in dir /proj/clarin/eduskunta) for each eaffile:
    for eaffile in */*/*.eaf; do ls /proj/clarin/eduskunta/`grep --max-count=1 'MEDIA_URL=' $eaffile | perl -pe 's/.*\/(.*\.mp4).*/\1/g;'` ; done > mp4-files.txt
    # List all session directories:
    for dir in */*/; do echo $dir ; done > session-dirs.txt
    # Make symbolic links to mp4 files in eaf session directories (rename the link according to directory name):
    paste mp4-files.txt session-dirs.txt | perl -pe 's/(.*)\t([^\/]+\/([^\/]+)\/)/ln -s -T \1 \2\3\.mp4/g;' | sh
    # Set RELATIVE_MEDIA_URL in eaf files (will point to mp4 file that will be uploaded to LAT):
    for eaffile in */*/*.eaf; do echo $eaffile | perl -pe 's/(.*\/(.*\.eaf))/perl -pi -e &s\/RELATIVE_MEDIA_URL=""\/RELATIVE_MEDIA_URL="\.\.\\\/Media\\\/\2"\/& \1/g;' ; done | perl -pe "s/&/'/g;" | sh
    
</nowiki>

## Collect information about the sessions

### Sequential numbers

Before fall 2015 (excluding 26.5.2015, the 8th session as told by google search) we get the sequential number from the name of the mp4 file:

<nowiki>
    
    ls /proj/clarin/eduskunta/*.mp4 | egrep '\/[0-9]{1,3}' | perl -pe 's/\/proj\/clarin\/eduskunta\///g; s/\.mp4//g; s/_/ /g; s/\.\././g; s/^([0-9]{1,3})\. /\1\t/g; s/\.[^ ]/. /g;' > tmp
    touch sequential.txt
    for year in {2008..2016}; do grep $year tmp | sort -n >> sequential.txt ; done
    # add manually "8       tiistaina 26. toukokuuta 2015"
    
</nowiki>

Starting from fall 2015, fetch all transcript pages from Parliament pages and extract the dates from them. The naming scheme is `https://www.eduskunta.fi/FI/vaski/Poytakirja/Sivut/PTK_{NUMBER}+{YEAR}.aspx` where `{NUMBER}` is the sequential number and `{YEAR}` the year. By googling we find out that we need to get transcripts from periods 8.9.2015 - 18.12.2015 and 2.2.2016 - 1.7.2016, .i.e pages from `PTK_29+2015` - `PTK_85+2015` and `PTK_1+2016` - `PTK_77+2016`.

<nowiki>
    
    for number in {29..85}; do wget "https://www.eduskunta.fi/FI/vaski/Poytakirja/Sivut/PTK_"$number"+2015.aspx"; done
    for number in {1..77}; do wget "https://www.eduskunta.fi/FI/vaski/Poytakirja/Sivut/PTK_"$number"+2016.aspx"; done
    for number in {29..85}; do grep 'pääsivu' "PTK_"$number"+2015.aspx" | (grep '<div class="NimekeTeksti" id="NimekeTeksti">' || echo "") | perl -pe 's/<div class="NimekeTeksti" id="NimekeTeksti">([^<]+).*/\1/g; s/.*>//g;' ; done > 2015-dates.txt
    for number in {29..85}; do echo $number ; done > 2015-numbers.txt
    for number in {1..77}; do grep 'pääsivu' "PTK_"$number"+2016.aspx" | (grep '<div class="NimekeTeksti" id="NimekeTeksti">' || echo "") | perl -pe 's/<div class="NimekeTeksti" id="NimekeTeksti">([^<]+).*/\1/g; s/.*>//g;' ; done > 2016-dates.txt
    for number in {1..77}; do echo $number ; done > 2016-numbers.txt
    paste 2015-numbers.txt 2015-dates.txt > 2015-sessions.txt
    paste 2016-numbers.txt 2016-dates.txt > 2016-sessions.txt
    # check files, at least 2016-sessions.txt needs "Tiistai 1.3.2016 klo 13.59—20.51" manually inserted for session 16
    
</nowiki>

Combine the results with `cat sequential.txt 2015-sessions.txt 2016-sessions.txt > all-sessions.txt` and **manually fix election years** (2011 and 2015) where consecutive numbering that has begun in the following year (2010 and 2014) continues until the elections have been held. Note that there are mp4 files that do not have an eaf file, so the combined list will have more entries than there are eaf files. Also notice that there are more plenary sessions than mp4 files in `/proj/clarin/eduskunta`. Unify the date formats:

<nowiki>
    
    cat all-sessions.txt | perl -pe 's/Maanantai/maanantaina/g; s/Tiistai/tiistaina/g; s/Keskiviikko/keskiviikkona/g; s/Torstai/torstaina/g; s/Perjantai/perjantaina/g; s/Lauantai/lauantaina/g; s/\.1\./. tammikuuta /g; s/\.2\./. helmikuuta /g; s/\.3\./. maaliskuuta /g; s/\.4\./. huhtikuuta /g; s/\.5\./. toukokuuta /g; s/\.6\./. kesäkuuta /g; s/\.7\./. heinäkuuta /g; s/\.8\./. elokuuta /g; s/\.9\./. syyskuuta /g; s/\.10\./. lokakuuta /g; s/\.11\./. marraskuuta /g; s/\.12\./. joulukuuta /g;' | perl -pe 's/kesakuuta/kesäkuuta/g; s/heinakuuta/heinäkuuta/g; s/maaliskuta/maaliskuuta/g;' > tmp && mv tmp all-sessions.txt
    
</nowiki>

### Original transcripts on Parliament pages

Before fall 2015 (excluding 26.5.2015), extract the sequential plenary session number from the name of the mp4 file to get the transcript link as `https://www.eduskunta.fi/FI/Vaski/sivut/trip.aspx?triptype=ValtiopaivaAsiakirjat&docid=ptk+{SEQUENTIAL_PLENARY_SESSION_NUMBER}/{YEAR}`.

Starting from fall 2015 (including 26.5.2015 which is the 8th session as found out by googling) the link to transcript is `https://www.eduskunta.fi/FI/vaski/Poytakirja/Documents/PTK_{SEQUENTIAL_PLENARY_SESSION_NUMBER}+{YEAR}.pdf`.

<nowiki>
    
    touch all-info.txt
    head -877 all-sessions.txt | perl -pe 's/(([^\t]+)\t[^ ]+ [^ ]+ [^ ]+ ([0-9]{4}))/\1\thttps:\/\/www.eduskunta.fi\/FI\/Vaski\/sivut\/trip.aspx?triptype=ValtiopaivaAsiakirjat&docid=ptk+\2\/\3/' >> all-info.txt
    # fix url of 26.5.2015 session as noted above, also "keskiviikkona 17. kesäkuuta 2009" which has time given
    tail -n +878 all-sessions.txt | perl -pe 's/(([^\t]+)\t[^ ]+ [^ ]+ [^ ]+ ([0-9]{4}).*)/\1\thttps:\/\/www.eduskunta.fi\/FI\/vaski\/Poytakirja\/Documents\/PTK_\2+\3.pdf/;' >> all-info.txt
    
</nowiki>

### Eaf directory 

Add column for corresponding eaf directory based on the date (not all of the eaf directories will exist but each existing one can be found in the list):

<nowiki>
    
    cat all-info.txt | perl -pe 's/tai /taina /g; s/.*na (([0-9]+)\. ([^ ]+) ([0-9]{4})).*/\4 \3 \2/g; s/ ([0-9])$/ 0\1/g; s/tammikuuta/01/g; s/helmikuuta/02/g; s/maaliskuuta/03/g; s/huhtikuuta/04/g; s/toukokuuta/05/g; s/kesäkuuta/06/g; s/heinäkuuta/07/g; s/elokuuta/08/g; s/syyskuuta/09/g; s/lokakuuta/10/g; s/marraskuuta/11/g; s/joulukuuta/12/g; s/ /-/g;' | paste all-info.txt - > tmp && mv tmp all-info.txt
    
</nowiki>

We now have for each plenary session: the sequential number (in Finnish), the date (in Finnish), the url to original transcript, and the eaf directory name.

### Dates and sequential numbers in English

Dates:

<nowiki>

    cat all-info.txt | cut -f 2 | perl -pe 's/([^ ]+) ([^ \.]+)\. ([^ ]+) ([^ ]+).*/\1 \3 the \2 \4/g; s/ 11 / 11th /g; s/ 12 / 12th /g; s/ 13 / 13th /g; s/1 /1st /g; s/2 /2nd /g; s/3 /3rd /g; s/([0-9]) /\1th /g; s/tammikuuta/January/g; s/helmikuuta/February/g; s/maaliskuuta/March/g; s/huhtikuuta/April/g; s/toukokuuta/May/g; s/kesäkuuta/June/g; s/heinäkuuta/July/g; s/elokuuta/August/g; s/syyskuuta/September/g; s/lokakuuta/October/g; s/marraskuuta/November/g; s/joulukuuta/December/g; s/maanantaina/Monday/g; s/tiistaina/Tuesday/g; s/keskiviikkona/Wednesday/g; s/torstaina/Thursday/g; s/perjantaina/Friday/g; s/lauantaina/Saturday/g; s/sunnuntaina/Sunday/g;' > english-dates.txt

</nowiki>

Sequential numbers:

`cat all-info.txt | cut -f 1 | perl -pe 's/11/11th/g; s/12/12th/g; s/13/13th/g; s/1$/1st/g; s/2$/2nd/g; s/3$/3rd/g; s/([0-9])$/\1th/g;' > english-ordinals.txt`

Then paste the results:

`cut -f 1 all-info.txt | paste - english-ordinals.txt > ordinals.txt && cut -f 2 all-info.txt | paste ordinals.txt - | paste - english-dates.txt > ordinals-and-dates.txt && cut -f 3- all-info.txt | paste ordinals-and-dates.txt - > tmp && mv tmp all-info.txt`

TODO: Check session 70/2009, it might have an extra clocktime.

We now have for each session: sequential number (in Finnish), sequential number (in English), date (in Finnish), date (in English), the url to original transcript, and the eaf directory name.

### Fix the dates

The following sessions are not found in the list as the eaf directory names have wrong dates:

<nowiki>
    
    2008-syksy/2008-09-17: 75._tiistaina_16._syyskuuta_2008.mp4
    2008-syksy/2008-09-22: 78._perjantaina_19._syyskuuta_2008.mp4
    2008-syksy/2008-09-24: 79._tiistaina_23._syyskuuta_2008.mp4
    2008-syksy/2008-10-27: 99._perjantaina_24._lokakuuta_2008.mp4
    2009-kevat/2009-02-28: 16._perjantaina_27._helmikuuta_2009.mp4
    2009-syksy/2009-09-19: 79._perjantaina_18._syyskuuta_2009.mp4
    2009-syksy/2009-11-28: 114._perjantaina_27.._marraskuuta_2009.mp4
    2010-kevat/2010-04-30: 45._torstaina_29._huhtikuuta_2010.mp4
    2010-syksy/2010-10-02: 93._perjantaina_1._lokakuuta_2010.mp4
    2010-syksy/2010-10-09: 97._perjantaina_8._lokakuuta_2010.mp4
    2010-syksy/2010-12-12: 129._perjantaina_10._joulukuuta_2010.mp4
    2011-kevat/2011-03-12: 170._perjantaina_11._maaliskuuta_2011.mp4
    2011-kevat/2011-05-14: 6._perjantaina_13._toukokuuta_2011.mp4
    2011-syksy/2011-09-21: 36._tiistaina_20._syyskuuta_2011.mp4
    2011-syksy/2011-10-29: 61._perjantaina_28._lokakuuta_2011.mp4
    2011-syksy/2011-12-17: 88._perjantaina_16._joulukuuta_2011.mp4
    2012-kevat/2012-04-23: 40._perjantaina_20._huhtikuuta_2012.mp4
    2014-kevat/2014-05-26: 57._perjantaina_23._toukokuuta_2014.mp4
    2015-syksy/2015-12-07: upload_1449226682_5665364664e19_432p_b3f7eacd.mp4 (google some text in eaf file -> 4.12.2015: https://www.eduskunta.fi/FI/vaski/PoytakirjaAsiakohta/Sivut/PTK_76+2015+5.aspx)
    2016-kevat/2016-05-02: upload_1461923649_57270a2fcc857_432p_c2e26d40.mp4 no session that day (google some text in eaf file -> 29.4.2016: https://www.eduskunta.fi/FI/vaski/PoytakirjaAsiakohta/Sivut/PTK_46+2016+3.aspx)
    
</nowiki>

Semi-automatically created move commands to get the dates right:

<nowiki>
    
    mv 2008-syksy/2008-09-17/2008-09-17.eaf 2008-syksy/2008-09-17/2008-09-16.eaf && mv 2008-syksy/2008-09-17/2008-09-17.mp4 2008-syksy/2008-09-17/2008-09-16.mp4 && mv 2008-syksy/2008-09-17 2008-syksy/2008-09-16
    mv 2008-syksy/2008-09-22/2008-09-22.eaf 2008-syksy/2008-09-22/2008-09-19.eaf && mv 2008-syksy/2008-09-22/2008-09-22.mp4 2008-syksy/2008-09-22/2008-09-19.mp4 && mv 2008-syksy/2008-09-22 2008-syksy/2008-09-19
    mv 2008-syksy/2008-09-24/2008-09-24.eaf 2008-syksy/2008-09-24/2008-09-23.eaf && mv 2008-syksy/2008-09-24/2008-09-24.mp4 2008-syksy/2008-09-24/2008-09-23.mp4 && mv 2008-syksy/2008-09-24 2008-syksy/2008-09-23
    mv 2008-syksy/2008-10-27/2008-10-27.eaf 2008-syksy/2008-10-27/2008-10-24.eaf && mv 2008-syksy/2008-10-27/2008-10-27.mp4 2008-syksy/2008-10-27/2008-10-24.mp4 && mv 2008-syksy/2008-10-27 2008-syksy/2008-10-24
    mv 2009-kevat/2009-02-28/2009-02-28.eaf 2009-kevat/2009-02-28/2009-02-27.eaf && mv 2009-kevat/2009-02-28/2009-02-28.mp4 2009-kevat/2009-02-28/2009-02-27.mp4 && mv 2009-kevat/2009-02-28 2009-kevat/2009-02-27
    mv 2009-syksy/2009-09-19/2009-09-19.eaf 2009-syksy/2009-09-19/2009-09-18.eaf && mv 2009-syksy/2009-09-19/2009-09-19.mp4 2009-syksy/2009-09-19/2009-09-18.mp4 && mv 2009-syksy/2009-09-19 2009-syksy/2009-09-18
    mv 2009-syksy/2009-11-28/2009-11-28.eaf 2009-syksy/2009-11-28/2009-03-27.eaf && mv 2009-syksy/2009-11-28/2009-11-28.mp4 2009-syksy/2009-11-28/2009-03-27.mp4 && mv 2009-syksy/2009-11-28 2009-syksy/2009-03-27
    mv 2010-kevat/2010-04-30/2010-04-30.eaf 2010-kevat/2010-04-30/2010-04-29.eaf && mv 2010-kevat/2010-04-30/2010-04-30.mp4 2010-kevat/2010-04-30/2010-04-29.mp4 && mv 2010-kevat/2010-04-30 2010-kevat/2010-04-29
    mv 2010-syksy/2010-10-02/2010-10-02.eaf 2010-syksy/2010-10-02/2010-10-01.eaf && mv 2010-syksy/2010-10-02/2010-10-02.mp4 2010-syksy/2010-10-02/2010-10-01.mp4 && mv 2010-syksy/2010-10-02 2010-syksy/2010-10-01
    mv 2010-syksy/2010-10-09/2010-10-09.eaf 2010-syksy/2010-10-09/2010-10-08.eaf && mv 2010-syksy/2010-10-09/2010-10-09.mp4 2010-syksy/2010-10-09/2010-10-08.mp4 && mv 2010-syksy/2010-10-09 2010-syksy/2010-10-08
    mv 2010-syksy/2010-12-12/2010-12-12.eaf 2010-syksy/2010-12-12/2010-12-10.eaf && mv 2010-syksy/2010-12-12/2010-12-12.mp4 2010-syksy/2010-12-12/2010-12-10.mp4 && mv 2010-syksy/2010-12-12 2010-syksy/2010-12-10
    mv 2011-kevat/2011-03-12/2011-03-12.eaf 2011-kevat/2011-03-12/2011-03-11.eaf && mv 2011-kevat/2011-03-12/2011-03-12.mp4 2011-kevat/2011-03-12/2011-03-11.mp4 && mv 2011-kevat/2011-03-12 2011-kevat/2011-03-11
    mv 2011-kevat/2011-05-14/2011-05-14.eaf 2011-kevat/2011-05-14/2011-05-13.eaf && mv 2011-kevat/2011-05-14/2011-05-14.mp4 2011-kevat/2011-05-14/2011-05-13.mp4 && mv 2011-kevat/2011-05-14 2011-kevat/2011-05-13
    mv 2011-syksy/2011-09-21/2011-09-21.eaf 2011-syksy/2011-09-21/2011-09-20.eaf && mv 2011-syksy/2011-09-21/2011-09-21.mp4 2011-syksy/2011-09-21/2011-09-20.mp4 && mv 2011-syksy/2011-09-21 2011-syksy/2011-09-20
    mv 2011-syksy/2011-10-29/2011-10-29.eaf 2011-syksy/2011-10-29/2011-10-28.eaf && mv 2011-syksy/2011-10-29/2011-10-29.mp4 2011-syksy/2011-10-29/2011-10-28.mp4 && mv 2011-syksy/2011-10-29 2011-syksy/2011-10-28
    mv 2011-syksy/2011-12-17/2011-12-17.eaf 2011-syksy/2011-12-17/2011-12-16.eaf && mv 2011-syksy/2011-12-17/2011-12-17.mp4 2011-syksy/2011-12-17/2011-12-16.mp4 && mv 2011-syksy/2011-12-17 2011-syksy/2011-12-16
    mv 2012-kevat/2012-04-23/2012-04-23.eaf 2012-kevat/2012-04-23/2012-04-20.eaf && mv 2012-kevat/2012-04-23/2012-04-23.mp4 2012-kevat/2012-04-23/2012-04-20.mp4 && mv 2012-kevat/2012-04-23 2012-kevat/2012-04-20
    mv 2014-kevat/2014-05-26/2014-05-26.eaf 2014-kevat/2014-05-26/2014-05-23.eaf && mv 2014-kevat/2014-05-26/2014-05-26.mp4 2014-kevat/2014-05-26/2014-05-23.mp4 && mv 2014-kevat/2014-05-26 2014-kevat/2014-05-23
    mv 2015-syksy/2015-12-07/2015-12-07.eaf 2015-syksy/2015-12-07/2015-12-04.eaf && mv 2015-syksy/2015-12-07/2015-12-07.mp4 2015-syksy/2015-12-07/2015-12-04.mp4 && mv 2015-syksy/2015-12-07 2015-syksy/2015-12-04
    mv 2016-kevat/2016-05-02/2016-05-02.eaf 2016-kevat/2016-05-02/2016-04-29.eaf && mv 2016-kevat/2016-05-02/2016-05-02.mp4 2016-kevat/2016-05-02/2016-04-29.mp4 && mv 2016-kevat/2016-05-02 2016-kevat/2016-04-29
    
</nowiki>

Now we have the [session data](https://github.com/eaxelson/fin-clarin-misc/blob/master/eduskunta/all-info.txt) ready.

## Create IMDI and metadata files for each plenary session from templates

Go through all directories and copy [template files](https://github.com/eaxelson/fin-clarin-misc/tree/master/eduskunta) there and set template variables to correct values. [Values](https://github.com/eaxelson/fin-clarin-misc/blob/master/eduskunta/template_fields.txt) to set in template files are:

<nowiki>
    
    Poytakirja.html.template:    {TRANSCRIPT_URL}          # grep 'YYYY-MM-DD' all-info.txt | cut -f 5
    YYYY-kevat.imdi.template:    {YYYY}                    # 
                                 {MM}                      # 
                                 {DD}                      # 
    YYYY-syksy.imdi.template:    {YYYY}                    # 
                                 {MM}                      # 
                                 {DD}                      # 
    YYYY-MM-DD.imdi.template:    {YYYY}                    # 
                                 {MM}                      # 
                                 {DD}                      # 
                                 {ORDINAL_FI}              # grep 'YYYY-MM-DD' all-info.txt | cut -f 1
                                 {ORDINAL_EN}              # grep 'YYYY-MM-DD' all-info.txt | cut -f 2
                                 {DATE_FI}                 # grep 'YYYY-MM-DD' all-info.txt | cut -f 3
                                 {DATE_EN}                 # grep 'YYYY-MM-DD' all-info.txt | cut -f 4
                                 {MP4_SIZE}                # ls -l --dereference --block-size=K YYYY-MM-DD/YYYY-MM-DD.mp4 | cut -f 5 -d ' ' | tr -d 'K'
                                 {EAF_SIZE}                # (see above)
                                 {HTML_SIZE}               # (see above)
                                 {TXT_SIZE}                # (see above)
    YYYY-MM-DD.txt.template:     {PUBLISHED_DATE_AND_TIME} # (can this be left out?)
                                 {VIDEO_URL}               # grep "MEDIA_URL" YYYY-MM-DD.eaf | perl -pe 's/[^"]*"([^"]+)".*/\1/g;'
                                 {TRANSCRIPT_URL}          # (see above in Poytakirja)
    
</nowiki>

### Copy templates

<nowiki>

    # First the IMDI files:
    
    # also set value of {YYYY} for syksy and kevat IMDI files when copying:
    for dir in *-syksy; do year=`echo $dir | perl -pe 's/-syksy//;'` && cat YYYY-syksy.imdi.template | perl -pe 's/\{YYYY\}/'$year'/g;' > $year-syksy.imdi ;  done
    for dir in *-kevat; do year=`echo $dir | perl -pe 's/-kevat//;'` && cat YYYY-kevat.imdi.template | perl -pe 's/\{YYYY\}/'$year'/g;' > $year-kevat.imdi ;  done

    # just copy the template files for session IMDI files, set variables later:
    for dir in */*/; do cp YYYY-MM-DD.imdi.template `echo $dir | perl -pe 's/([^\/]+\/)([^\/]+)\//\1\2.imdi/;'`; done

    # then the Poytakirja and txt files:
    for dir in */*/; do cp Poytakirja.html.template ${dir}Poytakirja.html ; done
    for dir in */*/; do echo cp YYYY-MM-DD.txt.template `echo $dir | perl -pe 's/([^\/]+\/)([^\/]+)\//\1\2\/\2.txt/;'`; done
    
</nowiki>

### IMDI files for directories 2008-syksy - 2016-kevat

Get corpus links to add to each kevat/syksy-YYYY.imdi file:

`for dir in 2008-syksy 2009-kevat 2009-syksy 2010-kevat 2010-syksy 2011-kevat 2011-syksy 2012-kevat 2012-syksy 2013-kevat 2013-syksy 2014-kevat 2014-syksy 2015-kevat 2015-syksy 2016-kevat  ; do for file in $dir/*.imdi; do echo $file ; done | perl -pe 's/^(.*)$/<CorpusLink Name ="">\1<\/CorpusLink>/g;' > $dir-corpus-links.txt ; done`

Just insert them manually for each IMDI file...

###  Metadata (.html and .txt) files

<nowiki>
    
    #!/bin/sh
    for dir in */; do
        
        dir=`echo $dir | tr -d '/'`
        info=`grep -m 1 $dir ../all-info.txt | perl -pe 's/\t/;/g;'`
        
        # escape slash and ampersand for sed
        transcript_url=`echo $info | cut -f 5 -d ';' | perl -pe 's/\//\\\\\//g; s/\&/\\\\&/g;'`
        echo sed -i "'s/{TRANSCRIPT_URL}/"$transcript_url"/'" $dir/$dir.txt
        echo sed -i "'s/{TRANSCRIPT_URL}/"$transcript_url"/'" $dir/Poytakirja.html
        
        # escape slash and ampersand for sed
        video_url=`grep -m 1 "MEDIA_URL" $dir/$dir.eaf | perl -pe 's/[^"]*"([^"]+)".*/\1/g;' | perl -pe 's/\//\\\\\//g; s/\&/\\\\&/g;'`
        echo sed -i "'s/{VIDEO_URL}/"$video_url"/'" $dir/$dir.txt
    
    done
    
</nowiki>

### Session IMDI files

TODO: add 'g' to sed commands as there are several substitutes to do on some lines...

<nowiki>
    
    #!/bin/sh
    for dir in */; do
    
        dir=`echo $dir | tr -d '/'`
        info=`grep -m 1 $dir ../all-info.txt | perl -pe 's/\t/;/g;'`
    
        ordinal_fi=`echo $info | cut -f 1 -d ';'`
        ordinal_en=`echo $info | cut -f 2 -d ';'`
        date_fi=`echo $info | cut -f 3 -d ';'`
        date_en=`echo $info | cut -f 4 -d ';'`
    
        mp4_size=`ls -l --dereference --block-size=K $dir/$dir.mp4 |  cut -f 5 -d ' ' | tr -d 'K'`
        eaf_size=`ls -l --dereference --block-size=K $dir/$dir.eaf | perl -pe 's/ +/ /g;' | cut -f 5 -d ' ' | tr -d 'K'`
        html_size=`ls -l --dereference --block-size=K $dir/Poytakirja.html | perl -pe 's/ +/ /g;' | cut -f 5 -d ' ' | tr -d 'K'`
        txt_size=`ls -l --dereference --block-size=K $dir/$dir.txt | perl -pe 's/ +/ /g;' | cut -f 5 -d ' ' | tr -d 'K'`
    
        echo sed -i "'s/{ORDINAL_FI}/'"\"$ordinal_fi.\""'/'" $dir.imdi
        echo sed -i "'s/{ORDINAL_EN}/'"\"$ordinal_en\""'/'" $dir.imdi
        echo sed -i "'s/{DATE_FI}/'"\"$date_fi\""'/'" $dir.imdi
        echo sed -i "'s/{DATE_EN}/'"\"$date_en\""'/'" $dir.imdi
    
        echo sed -i "'s/{MP4_SIZE}/'"\"$mp4_size\""'/'" $dir.imdi
        echo sed -i "'s/{EAF_SIZE}/'"\"$eaf_size\""'/'" $dir.imdi
        echo sed -i "'s/{HTML_SIZE}/'"\"$html_size\""'/'" $dir.imdi
        echo sed -i "'s/{TXT_SIZE}/'"\"$txt_size\""'/'" $dir.imdi
    
        year=`echo $dir | perl -pe 's/^([0-9]{4}).*/\1/'`
        month=`echo $dir | perl -pe 's/^[0-9]{4}-([0-9]{2}).*/\1/'`
        day=`echo $dir | perl -pe 's/^[0-9]{4}-[0-9]{2}-([0-9]{2})/\1/'`
    
        echo sed -i "'s/{YYYY}/'"$year"'/'" $dir.imdi
        echo sed -i "'s/{MM}/'"$month"'/'" $dir.imdi
        echo sed -i "'s/{DD}/'"$day"'/'" $dir.imdi
    
    done
    
</nowiki>

## Referring to LAT sessions from Korp

Collect the nodeids by running
`psql -U postgres corpusstructure -c "select nodeid,url,pid from archiveobjects where url like '%eduskunta%';"`
on lat server (ask Martin to do this).
Link is something like:

`https://lat.csc.fi/ds/annex/runLoader?viewType=timeline&nodeid=MPI17182&time=10000&duration=5000`

List sessions of a season sorted by the size of the mp4 files and filter out sessions that do not exceed the limit for LAT/Lamus. 110 MB is one option:

<nowiki>
    
    for file in 2008-syksy/*/*.mp4; do printf $file" "; ls -l --dereference --block-size=M $file | perl -pe 's/ +/ /g;' | cut -f 5 -d ' ' | tr -d 'M' ; done | perl -pe 's/^(.*) (.*)$/\2 \1/g;' | sort -n | egrep '(^[0-9] )|(^[0-9][0-9] )|(^10[0-9] )'
    
</nowiki>

but it lets some too big sessions pass. 110 000 000 bytes doesn't:

<nowiki>
    
    for file in 2008-syksy/*/*.mp4; do printf $file" "; ls -l --dereference $file | perl -pe 's/ +/ /g;' | cut -f 5 -d ' ' ; done | perl -pe 's/^(.*) (.*)$/\2 \1/g;' | sort -n | egrep -v '^(([^1][0-9])|(^1[^0]))[0-9]{7} '
    
</nowiki>

but it can be too strict in some cases. We use the 110 MB limit and manually skip sessions that are rejected by lamus (`2008-syksy/2008-10-21` and `2011-11-23`, although there are some slightly bigger files that pass, don't know why...).

## Old information, go through this...

Video files at `/proj/clarin/eduskunta` (resolution lowered for LAT). The naming scheme is `{SEQUENTIAL_PLENARY_SESSION_NUMBER}._{DAY_OF_THE_WEEK}_{DAY_OF_THE MONTH}._{MONTH}_{YEAR}.mp4`, e.g. "108._perjantaina_9._marraskuuta_2012.mp4" until spring 2015. From fall 2015 (and also "2015-05-26.eaf") video files are named something like "upload_1465987878_5761b4716659a_432p_c1b33393.mp4" or "sessio_23_10_2015-13_03_36_432p_551f0113.mp4". For "upload"s, the name of the eaf file and directory are taken from the upper-level directory in the original URL visible in MEDIA_URL field (e.g. 2016-kevat/2016-06-15/2016-06-15.eaf:    <MEDIA_DESCRIPTOR MEDIA_URL="https://down0-80133-down0.dna.qbrick.com/80133-down0/ncode/2016-06-15/upload_1465987878_5761b4716659a_432p_c1b33393.mp4" ) but for "sessio"s, from the actual filename (which sometimes has a different date than the upper-level directory, e.g.:

<nowiki>
    
    2015-syksy/2015-09-08/2015-09-08.eaf:    <MEDIA_DESCRIPTOR MEDIA_URL="https://down0-80133-down0.dna.qbrick.com/80133-
      down0/ncode/2015-09-09/sessio_08_09_2015-13_58_58_432p_341854a0.mp4" MIME_TYPE="video/mp4" RELATIVE_MEDIA_URL=""/>
    2015-syksy/2015-09-09/2015-09-09.eaf:    <MEDIA_DESCRIPTOR MEDIA_URL="https://down0-80133-down0.dna.qbrick.com/80133-
      down0/ncode/2015-09-09/sessio_09_09_2015-13_59_56_432p_5854f4ec.mp4" MIME_TYPE="video/mp4" RELATIVE_MEDIA_URL=""/>
    
</nowiki>

IMDI template files in [fin-clarin-misc repo](https://github.com/eaxelson/fin-clarin-misc/tree/master/eduskunta).

***Todo:*** some missing sessions, e.g. 131st session in year 2012.
Both [video](https://down0-80133-down0.dna.qbrick.com/80133-down0/Syysistuntokausi_2012/131._maanantaina_17._joulukuuta_2012.mp4) and [transcript](https://www.eduskunta.fi/FI/Vaski/sivut/trip.aspx?triptype=ValtiopaivaAsiakirjat&docid=ptk+131/2012) exist. Also there are eaf files that have no annotation, at least `2014-10-21-0.eaf`.

***Note:*** extra underscores in filenames `109._keskiviikkona_19._marraskuuta_2008_.mp4` and `95._tiistaina_21._lokakuuta_2008_.mp4`. Also `70._keskiviikkona_17._kesäkuuta_2009_klo_10_-_12.mp4` and `114._perjantaina_27.._marraskuuta_2009.mp4`. These inconsistencies seem to come from Parliament web pages.

***Note:*** eaf directories and files sometimes have `-0` in them, e.g. `2011-09-23-0`. This means the first(?) plenary session of that day (in this case September the 23rd 2011).

***NOTE:*** on election years (2011 and 2015), consecutive numbering that has begun in the following year (2010 and 2014) continues until the elections have been held (?).

Folder "FIN_CLARIN_PARLIAMENT_TRANSCRIPTIONS_1.2" can be used as an example for generating the imdi structure (but notice that eaf files are broken). 

Eaf files from Martin (use `Eduskunta_eaf_imdi.zip`). **Note** that `RELATIVE_MEDIA_URL` pointing to mp4 files has an empty value, so it must be added (`../Media/FILENAME`). Not clear what the value of MEDIA_URL should be. Also **Note** that eaf files cannot have BOM - if needed remove it with `sed '1s/^\xEF\xBB\xBF//' < orig.txt > new.txt`.

[Example session](http://hdl.handle.net/11113/00-0000-0000-0000-3AAD-3@view) at LAT
 (`/proj/clarin/eduskunta/esim_2008-09-09/` is the same in raw format). The structure of the example:

<nowiki>
    
    Eduskunta/
        eduskunta/
            2008 syksy/
                2008_079/
                    2008_079.eaf  # eaf file
                    2008_079.mp4  # small mp4 file?
                    79._tiistaina_23._syyskuuta_2008.mp4  # full resolution mp4 file?
                    Poytakirja.html  # link to transcription at official parliament pages 
    
</nowiki>

No TextGrid file, eaf is enough. Low resolution mp4 file for Annex tools, original full resolution mp4 file not needed, enough if there is a link to it pointing to Eduskunta pages. Poytakirja and metadata files are included?

Metadata file should have `.txt` extension so that Lamus understands it.

The contents of metadata file:

<nowiki>
    
    Published: 2008-09-09 13:29:46
    Video: https://down0-80133-down0.dna.qbrick.com/80133-down0/Syysistuntokausi_2008/71._tiistaina_9._syyskuuta_2008.mp4
    Transcript: https://www.eduskunta.fi/FI/Vaski/sivut/trip.aspx?triptype=ValtiopaivaAsiakirjat&docid=ptk+71/2008
    
</nowiki>

Metashare records for [download version](http://urn.fi/urn:nbn:fi:lb-2017030901) and [LAT version](http://urn.fi/urn:nbn:fi:lb-201407305).

[Scripts](https://github.com/CSCfi/Kielipankki/tree/master/scripts/lat/eduskunta) at Kielipankki Github pages.

<nowiki>
    
    # files that do not follow naming scheme
    ls /proj/clarin/eduskunta/*.mp4 | grep -v 'upload' | grep -v 'sessio' | perl -pe 's/\/proj\/clarin\/eduskunta\///g;' | egrep -v '^[0-9]{1,3}\._(maanantaina|tiistaina|keskiviikkona|torstaina|perjantaina|lauantaina)_[0-9]{1,2}\._(tammikuuta|helmikuuta|maaliskuuta|huhtikuuta|toukokuuta|kesäkuuta|kesakuuta|heinäkuuta|syyskuuta|lokakuuta|marraskuuta|joulukuuta)_[0-9][0-9][0-9][0-9]\.mp4$'
    
    # sorted list of all mp4s 
    ls /proj/clarin/eduskunta/*.mp4 | grep -v 'upload' | grep -v 'sessio' | perl -pe 's/\/proj\/clarin\/eduskunta\///g;' | perl -pe 's/^([0-9])\./00\1\./; s/^([0-9][0-9])\./0\1\./;' | perl -pe 's/^(.*_([0-9][0-9][0-9][0-9])\.mp4)$/\2\1/g;' | sort -n

    # rename mp4 filenames (rename-mp4-filenames.sh)
    
    ls /proj/clarin/eduskunta/*.mp4 | # list all mp4 filenames \
    grep -v 'upload' | # but no upload \
    grep -v 'sessio' | # or sessio files \
    perl -pe 's/\/proj\/clarin\/eduskunta\///g;' | # get rid of prefix \
    perl -pe 's/\.\./\./g; s/_klo_[0-9]{1,2}_\-_[0-9]{1,2}//g;' | # and some irregularities in filenames  \
    # then change months into numbers (minding some typos and inconsistent ascii chars) \
    perl -pe 's/tammikuuta/1\./g; \
    s/helmikuuta/2\./g; \
    s/maaliskuu?ta/3\./g; \
    s/huhtikuuta/4\./g; \
    s/toukokuuta/5\./g; \
    s/kes(a|ä)kuuta/6\./g; \
    s/hein(a|ä)kuuta/7\./g; \
    s/syyskuuta/9\./g; \
    s/lokakuuta/10\./g; \
    s/marraskuuta/11\./g; \
    s/joulukuuta/12\./g;' | \
    perl -pe 's/^([0-9]{1,3})\._[a-z]+_([0-9]{1,2}\.)/\1\-\2/;' | # get rid of weekdays \
    tr -d '_' | # remove extra underscores \
    perl -pe 's/\-([0-9]\.)/\-0\1/g; s/\.([0-9]\.)/\.0\1/g;' | # require days and months to have two digits \
    perl -pe 's/([0-9]{1,3})\-([0-9]{2})\.([0-9]{2})\.([0-9]{4})/\4-\3-\2\-\1/;' # convert filename to YYYY-MM-DD-SESSION.mp4
     
    # make symbolic links to original (sometimes very large) files
    ./rename-mp4-files.sh > renamed.txt
    ls /proj/clarin/eduskunta/*.mp4 | grep -v 'upload' | grep -v 'sessio' > original.txt
    paste original.txt renamed.txt | perl -pe 's/(.*)\t(.*)/ln -s -T \1 \2/g;'
    
    # make directories for each season and year
    mkdir 2008-syksy
    for year in {2009..2014}; do for season in kevat syksy; do mkdir $year-$season ; done ; done
    mkdir 2015-kevat
    
    # move symbolic links under correct directories
    ls 2008-*.mp4 | egrep -v '^[0-9]{4}\-0[1-7]' > syksy-2008.txt
    for year in {2009..2014}; do
    ls $year-*.mp4 | egrep '^[0-9]{4}\-0[1-7]' > kevat-$year.txt
    ls $year-*.mp4 | egrep -v '^[0-9]{4}\-0[1-7]' > syksy-$year.txt
    done
    ls 2015-*.mp4 | egrep '^[0-9]{4}\-0[1-7]' > kevat-2015.txt
    
    cat syksy-2008.txt | perl -pe 's/^(.*)$/mv \1 2008-syksy\//g;'
    for year in {2009..2014}; do
    cat kevat-$year.txt | perl -pe 's/^(.*)$/mv \1 '$year'-kevat\//g;'
    cat syksy-$year.txt | perl -pe 's/^(.*)$/mv \1 '$year'-syksy\//g;'
    done
    cat kevat-2015.txt | perl -pe 's/^(.*)$/mv \1 2015-kevat\//g;'
    
    # for each directory, make subdirectory YYYY-MM-DD for each mp4 file on a given day
    # (sometimes two files on same day) and move that file under the subdirectory
    ls | perl -pe 's/^(([0-9]{4}\-[0-9]{2}-[0-9]{2}).*)$/mkdir \2 \; mv \1 \2\//;'
    
    # find days with two sessions (and fix them manually)
    ls *-kevat/*/ | perl -pe 's/(:|4)\n/\1 /g;' | grep '4 2'
    ls *-syksy/*/ | perl -pe 's/(:|4)\n/\1 /g;' | grep '4 2'
    
</nowiki>

