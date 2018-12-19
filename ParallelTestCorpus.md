# An example of creating a parallel corpus on taito

<nowiki>
    
    PATH=$PATH:/proj/clarin/korp/cwb/bin:/proj/clarin/korp/scripts
    korp-make --no-package --no-lemgrams --verbose --input-attributes "" test_asd_fi asdfi20000001.vrt
    korp-make --no-package --no-lemgrams --verbose --input-attributes "" test_asd_sv asdsv20000001.vrt
    cwb-align -v -r /proj/clarin/korp/corpora/registry/ -o test_asd_fi_sv.align -V link_id test_asd_fi test_asd_sv link
    cwb-align -v -r /proj/clarin/korp/corpora/registry/ -o test_asd_sv_fi.align -V link_id test_asd_sv test_asd_fi link
    cwb-regedit -r /proj/clarin/korp/corpora/registry/ test_asd_fi :add :a test_asd_sv
    cwb-regedit -r /proj/clarin/korp/corpora/registry/ test_asd_sv :add :a test_asd_fi
    
    cwb-align-encode -v -r /proj/clarin/korp/corpora/registry/ -D test_asd_fi_sv.align
    cwb-align-encode -v -r /proj/clarin/korp/corpora/registry/ -D test_asd_sv_fi.align
    # both give "I skipped 0 0:1 alignments and 0 1:0 alignments.", this shouldn't be a problem
    
    korp-make-corpus-package.sh --target-corpus-root /v/corpora/ --database-format tsv --include-vrt-dir test_asd test_asd_fi test_asd_sv
    # Created corpus package /proj/clarin/korp/corpora/pkgs/test_asd/test_asd_korp_20180215-02.tgz
    
</nowiki>