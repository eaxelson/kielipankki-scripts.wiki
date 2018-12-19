# Ha corpus

## The data

   * kitxtall.txt: stories (contains one non-ascii non-utf8 character 'é' in word fiancé on line 8644; empty \t and \m lines on lines 10364 and 10365; missing title on line 10369; second consecutive \nt on line 10562 not handled by the parser)

   * kiphrall.txt: sentences (contains empty text value on line 317; 4 \rf ranges followed by several sentences, maybe these can be manually fixed:)

<nowiki>
    
    1724:\rf BF165-175 (BFS01): only six sentences BF165-170
    2326:\rf BF235-241 (BFS02): only six sentences BF235-240
    5417:\rf BF565-572 (BFS03): only five sentences BF565-569
    5989:\rf BF668-678 (BFS04): only nine sentences BF668-676
    
</nowiki>

   * kiphral2.txt: sentences (contains \rf followed by \dt on many lines, and sometimes another \dt at the end, which should be used?)

   * All three above contain sentences where alignments do not fully match. The scripts warn about them and they must be manually fixed (by adding more space):

<nowiki>
    
    \t Kandi P. ni   nyina     wa      L. na   A.
                                       ^
    \m kandi    ni-  nyina     u-    a    na
    \g again    be-  mother:1a NCL1- of   and
    \p conj     cop- n         dp-   part conj
    

    \t Ni   Kigoma nyene      ndahashimye.
            ^
    \m ni-  Kigoma nyene      n-   la-   ha-    shiima -ye
    \g and- ***    thoroughly 1ps- pres- NCL16- thank  -perf
    \p conj-propn  adv        sp-  tm-   op-    v      -am
    
</nowiki>

   * Kihamdf1.lex: lexemes
   * a book in Ha language?
   * audio files

## Scripts, metadata etc.

[Scripts](https://github.com/eaxelson/fin-clarin-misc/tree/master/ha)

[Korp frontend test branch](https://github.com/CSCfi/korp-frontend/tree/ha)

[Korp test branch](https://korp.csc.fi/test-ha/?mode=other_languages#?lang=fi&prequery_within=sentence&cqp=%5B%5D&corpus=ha_stories,ha_sentences)

[META-SHARE record](http://urn.fi/urn:nbn:fi:lb-2017022101) (the Korp version)

## Compilation on taito-shell

<nowiki>
    
    PATH=$PATH:/proj/clarin/korp/cwb/bin:/proj/clarin/korp/scripts
    korp-make --force --corpus-root="/proj/clarin/korp/corpora" --log-file=log --verbose --lemgram-posmap="lemgram_posmap_ha.tsv" --input-attrs="lemma morphemes gloss_full pos_full gloss pos/" ha_stories ha_stories.vrt
    korp-make --force --corpus-root="/proj/clarin/korp/corpora" --log-file=log --verbose --lemgram-posmap="lemgram_posmap_ha.tsv" --input-attrs="lemma morphemes glos_full pos_full gloss pos/" ha_sentences ha_sentences_1.vrt ha_sentences_2.vrt
    
</nowiki>

Warning: '|yumvye..' is not a valid feature set for -P lex/, replaced by empty set | (input line #3141)

## Tags used in source files

Stories and sentences:

| *tag* | *explanation* | *note* |
| ----- | ------------- | ------ |
| \dt | date of story or sentence | e.g. "30/May/2001" |
| \f | English translation of sentence | can be empty or "?" |
| \g | English gloss |  |
| \m | morphological analysis |  |
| \n | informant and name of story | e.g. "BWS01: Story of a King", "EBS01 Cooking" |
| \fn | Swahili translation of sentence | can be empty, used only for sentence data |
| \nt | note | given after translation, can be empty |
| \p | part-of-speech |  |
| \rf | reference/id of sentence | e.g. "EB1033", "BW127d", "BW167&168", "BW185, 186" |
| \st | modality of sentence | e.g. "Decl", "Imperat Subjunc", can be empty |
| \t | original sentence |  |

Lexemes:

| *tag* | *explanation* | *note* |
| ----- | ------------- | ------ |
| \lx | lexeme | 
| \ps | part of speech |
| \pd | paradigm |
| \ge | gloss English |
| \de | definition |
| \gn | gloss national (Swahili) |
| \re | reverse | for compiling a dictionary |
| \ton | tone |
| \a | alternative | used in interlinearization for describing phonemic changes |
| \u | underlying | see above |
| \rf | reference |
| \xv | example vernacular (Ha) |
| \xe | example English |
| \cf | compare |
| \nt | note |
| \dt | date |

## How tags are represented in vrt format

| *tag* | *representation* |
| ----- | ---------------- |
| \dt | Calculate whole range for &lt;text&gt; _datefrom_ and _dateto_. &lt;sentence&gt; _date_ or &lt;chapter&gt; _date_  (22/7/2002 - 9/7/2004 for stories, 27/1/2001 - 8/7/2004 for sentences 1 and 7/1/2000 - 24/11/2003 for sentences 2) |
| \f | &lt;sentence&gt; _transl_en_ |
| \g | via --input-attrs="lemma morph gloss pos" |
| \m | via --input-attrs="lemma morph gloss pos" |
| \n | &lt;chapter&gt; _title_ and _informant_ |
| \fn | &lt;sentence&gt; _transl_sw_ |
| \nt | &lt;sentence&gt; _note_ |
| \p | via --input-attrs="lemma morph gloss pos" |
| \rf | &lt;sentence&gt; _reference_ |
| \st | &lt;sentence&gt; _mode_ |
| \t | via --input-attrs="lemma morph gloss pos" |

&lt;sentence&gt; has `id` and can have `mood`, `transl_en`, `reference`, `date`, `note` and `transl_sw`.
&lt;chapter&gt; has `id`, `title` and `informant`

## set of pos

<nowiki>
    
    grep '\\p' ha-stories-corrected.txt | perl -pe 's/\\p //g;' | perl -pe 's/^[^-]+\-//g;' | perl -pe 's/\-[^-]+$/\n/g;' | perl -pe 's/[^ -]+\-//g;' | perl -pe 's/\-[^ ]+//g;' | perl -pe 's/ +/ /g;' | perl -pe 's/ /\n/g;' | sort | uniq
    
</nowiki>

Some punctuation chars '-', '?', '/', unknown '***'. One empty \p line in stories_1.

## The SFM format

Text, morphological analysis, English gloss, POS (note that punctuation characters must be preprocessed):

<nowiki>
    
    \t "Jewe    mama,     simvuga                 icho
    \m jewe     maama     si-      mu-       vuga icho
    \g I:1ps    mother:1a 1sg.neg- 3ps/NCL1- say  that:7
    \p perspron n         sp-      op-       v    dempron
    
</nowiki>

Some fields may be empty or undefined:

<nowiki>
    
    \t menya gusa mukoobaabaziiye
    \m menya gusa mu- ko *obaabazii -ye
    \g know  only
    \p v     adv
    
</nowiki>

<nowiki>
    
    \t Yaashuuhe             chaane / nyene.
    \m ya-   shuuha -e       chaane   nyene
    \g NCL6- boil   -subjunc really   thoroughly
    \p op-   v      -am      adv      adv
    
</nowiki>

<nowiki>
    
    \t Kamana numupfumu.
    \m Kamana n-    umu-  pfumu
    \g ***    and-  NCL1- doctor:1/2
    \p propn  conj- cp-   n
    
</nowiki>

Sometimes alignment is not consistent if there are words that have empty/undefined \m, \g and \p. These must be manually fixed or preprocessed:

<nowiki>
    
    \t Kandi P. ni   nyina     wa      L. na   A.
    \m kandi    ni-  nyina     u-    a    na
    \g again    be-  mother:1a NCL1- of   and
    \p conj     cop- n         dp-   part conj
    
</nowiki>