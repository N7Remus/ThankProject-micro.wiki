# Akkumulátor

Az áramellátásért egy 8000mAh-os, 12V-os lítiumion-akkumulátor felel.

Az akkumulátor méretét tekintve 127 x 65 x 23mm. A kimeneti feszültsége 10.8 - 12.6 DC, a kimeneti 

áramerőssége pedig 1 - 2.4A.

A 12V-ot átalakítottuk 5V-ra, egy LM2596-os típusú léptető modul segítségével. Erre a lépésre azért volt szükség,

mivel a tankot hajtó motoroknak elengedhetetlen hogy 12V-ról üzemeljenek, ugyanakkor a mikroszámítógép

üzemeltetéséhez csupán 5V-ra van szükségünk. Tehát ez azt eredményezi, hogy az akkumulátorból

indul egy 12V-os ág a motorhoz, illetve egy 12-ből 5V-ra átalakított ág a mikroszámítógépbe.

Az eddig említett eszközökkel felmerült egy olyan probléma, hogy hogy az akkumulátor az elvártnál 

rövidebb időtartam alatt lemerült. Ebből az okból kifolyólag úgy döntöttünk, hogy alkalmazunk egy második akkumulátort.

Ez utóbbi egy 5000mAh kapacitású.

