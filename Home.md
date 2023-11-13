Welcome to the digitue-gt wiki!

Here we describe the OCR process made for the [DigiTheo](http://idb.ub.uni-tuebingen.de/digitue/theo) collection from University Library of Tübingen.
Some examples of the generated fulltexts for books and journals from that collection are shown using the UB Mannheim instance of the DFG Viewer.

In addition, selected prints of other [OpenDigi collections](http://idb.ub.uni-tuebingen.de/digitue) were also processed with the same OCR tool and model. They are shown here, too.

## TODO
Open tasks / issues:
* ~Not all image filenames use the pattern `*_nnnn.jp2` or `*_nnnnn.jp2` with `nnnn` or `nnnnnn` being the page number (4 or 5 digits with leading 0). Some add a `a`, `b` and maybe other characters after the page number. Those cases which occur in 6 books and 227 journal issues are currently not handled, so OCR is missing for such pages.~ Fixed.
* ~Text recognition for journals of DigiTheo still unfinished.~ Finished 2022-08-28.
* Integrate ALTO results into environment at UB Tübingen and show the OCR at https://opendigi.ub.uni-tuebingen.de/digitue/.
 
## Preparing the environment for text recognition

The following instructions assume that a Linux or similar (MacOS is also fine) environment is available.
WSL on Windows 10/11 can also be used.

Some basic programs like `curl` and `python3` should be installed first.
The OCR software `kraken` is installed in a virtual Python3 environment which must be activated for running text recognition:
```
python3 -m venv venv
source venv/bin/activate
pip install -U pip setuptools
```


## Getting the data for text recognition (OCR)

These command lines can be used to get the list of books and journals in a collection (here: `theo`) of UB Tübingen:

```
# Get list of books.
curl -sS http://idb.ub.uni-tuebingen.de/digitue/theo | grep a.href=..opendigi | sed s/.*opendigi.// | sed 's/.>//' | tee monographien
# Get list of journals.
curl -sS http://idb.ub.uni-tuebingen.de/digitue/theo | grep a.href...digitue/theo.... | grep -v html | sed s/.*theo.// | sed 's/.>//' | tee zeitschriften
# Get list of journal issues.
for zeitschrift in $(cat zeitschriften); do curl -sS http://idb.ub.uni-tuebingen.de/opendigi/$zeitschrift|grep a.href=..opendigi.*span|grep -v pdf|sed s/.*opendigi.//|sed 's/.>.*//'; done|tee ausgaben
```

With that lists it is easy to get all METS files:
```
# Get METS files for books.
for i in $(cat monographien); do dir=Monographien/$i; mkdir -pv $dir; (cd $dir; wget http://idb.ub.uni-tuebingen.de/opendigi/$i/mets); done
# Get METS files for journals.
for i in $(cat ausgaben); do dir=Zeitschriften/$i; mkdir -pv $dir; (cd $dir; wget http://idb.ub.uni-tuebingen.de/opendigi/$i/mets); done
```

The METS files can be used to get the list of images (here: only for books) and to download them as JPEG files:
```
# Get images which have 4 digits for the image number.
for i in $(cat monographien); do dir=Monographien/$i; mkdir -pv $dir; echo $i; (cd $dir; n=1; while test $n -le 999; do file=$(printf %s_%04u.jpg $i $n); url=$(printf http://idb.ub.uni-tuebingen.de/opendigi/image/%s/%s_%04u.jp2/full/full/0/default.jpg $i $i $n); (test -f $file && echo $file exists) || (grep -q ${file/jpg/jp2} mets && echo $file && curl -sS -o $file $url) || break; n=$(expr $n + 1); done); done
# Get images which have 5 digits for the image number.
for i in $(cat monographien); do dir=Monographien/$i; mkdir -pv $dir; echo $i; (cd $dir; n=1; while test $n -le 999; do file=$(printf %s_%05u.jpg $i $n); url=$(printf http://idb.ub.uni-tuebingen.de/opendigi/image/%s/%s_%05u.jp2/full/full/0/default.jpg $i $i $n); (test -f $file && echo $file exists) || (grep -q ${file/jpg/jp2} mets && echo $file && curl -sS -o $file $url) || break; n=$(expr $n + 1); done); done
```

## Running text recognition

The text recognition initially used `kraken` with the _reichsanzeiger_  model from UB Mannheim.
Get and install that model once before running OCR.
```
# Get and install model file. Up to now, model 23 is the best one, so get that.
curl -o ~/.config/kraken/reichsanzeiger.mlmodel https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/kraken/reichsanzeiger-gt/reichsanzeiger_23.mlmodel
```

As some OCR results with italic text showed high error rates,
the model was later replaced by a new model which had been improved by additional training.
```
# Get and install improved model file.
curl -o ~/.config/kraken/digitue_best.mlmodel https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/kraken/digitue-gt/digitue_best.mlmodel
```

Then run the OCR on selected images:
```
# Don't use multithreading. It wastes a lot of CPU resources and does not produce the OCR much faster.
export OMP_NUM_THREADS=1

# Create ALTO files for all page images.
kraken -a -I "*/*.jpg" -o .xml segment -bl ocr -m digitue_best.mlmodel
```
The created ALTO files contain not only the detected words with coordinates and recognition confidence values,
but also the glyphs with their corresponding information.
The word and glyph confidences can be used to detect problematic OCR results.
The DFG viewer does not need the glyph level, so that rather large data part can be removed in an additional step.

For maximum throughput it is possible to run one `kraken` process per CPU core (or two if hyperthreading is supported).
OCR production for _DigiTheo_ used up to 32 threads on one server and up to 44 threads on another server.

![OCR progress over time](https://pbs.twimg.com/media/FbRljzBXoAEFTm5?format=png)

Parts of the production also used GPU resources, but it was not possible to run more than 5 `kraken` processes on a GPU with 24 GB RAM.
The GPU is only used for small parts of the OCR process and does not improve the performance.
Therefore using the GPU was stopped after some days,
and the best performance was achieved using single threaded CPU based `kraken` processes only.

![kraken process view](https://pbs.twimg.com/media/FbRt0vCWAAkN7Xo?format=png)

## Cleaning the results

The model which was used for kraken OCR is able to recognize the unicode _COMBINING LATIN SMALL LETTER E_.
Normally that combining character should only be used for German umlauts, which means it should only occur after A, O, U, a, o, u.
To find other occurrences in the ALTO results, this command can be executed:

    find * -name "*.xml"|xargs grep  ͤ|grep -v -E "Aͤ|Oͤ|Uͤ|aͤ|oͤ|uͤ"|grep -v 'CONTENT="ͤ"'

Especially the combination of a normal umlaut and _COMBINING LATIN SMALL LETTER E_ occurs rather often and can be fixed with a simple replacement:

    find * -name "*.xml"|xargs grep -l -E "Äͤ|Öͤ|Üͤ|äͤ|öͤ|üͤ"|xargs perl -pi -e 's/Äͤ/Aͤ/g; s/Öͤ/Oͤ/g; s/Üͤ/Uͤ/g; s/äͤ/aͤ/g; s/öͤ/oͤ/g; s/üͤ/uͤ/g'

After that there still remain unexpected _COMBINING LATIN SMALL LETTER E_, for example "Biſchdͤffe", "Auflbͤſungen" or "hebrdͤiſch".
These can be fixed separately or simply be ignored as their number is relatively small.

## Results (examples)
### DigiAltori
* [MDOG_1898_000](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2FMDOG_1898_000.xml) – Antiqua
* [MDOG_1968_100](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2FMDOG_1968_100.xml) – Antiqua

### DigiKrimdok
* [pic_01](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2Fpic_01.xml) – historische Antiqua, teilweise kursiv, italienisch, s/w, **Nachtraining sinnvoll**

### DigiTheo
#### Monographien
* [andlaw1863](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fandlaw1863.xml)
* [baur1827](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fbaur1827.xml)
* [baur1834](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fbaur1834.xml)
* [baur1836](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fbaur1836.xml)
* [baur1855](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fbaur1855.xml)
* [baur1860](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fbaur1860.xml)
* [baur1861](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fbaur1861.xml)
* [beck1836](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fbeck1836.xml)
* [beck1838](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fbeck1838.xml)
* [beck1843](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fbeck1848.xml)
* [beck1848](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fbeck1843.xml)
* [beck1879](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fbeck1879.xml)
* [bengel1831](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fbengel1831.xml)
* [dieringer1849](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fdieringer1849.xml)
* [drey1819](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fdrey1819.xml)
* [drey1834](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fdrey1834.xml)
* [evthfaktue1830](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fevthfaktue1830.xml)
* [ewald1842](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fewald1842.xml)
* [ewald1848](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fewald1848.xml)
* [feilmoser1830](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Ffeilmoser1830.xml)
* [flatt1806](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fflatt1806.xml)
* [gottschick1891](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fgottschick1891.xml)
* [gottschick1893](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fgottschick1893.xml)
* [gottschick1901](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fgottschick1901.xml)
* [gratz_1817](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fgratz_1817.xml)
* [harless1834](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fharless1834.xml)
* [hase1855](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fhase1855.xml)
* [hefele1870](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fhefele1870.xml)
* [hirscher1843](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fhirscher1843.xml)
* [hirscher1849](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fhirscher1849.xml)
* [kautysch1883](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fkautysch1883.xml)
* [kautysch1900](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fkautysch1900.xml)
* [keppler1883](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fkeppler1883.xml)
* [knobel1844](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fknobel1844.xml)
* [koestlin1815](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fkoestlin1815.xml)
* [kuhn1838](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fkuhn1838.xml)
* [linsenmann1877](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Flinsenmann1877.xml) – kursiv, **Nachtraining durchgeführt, [neues Ergebnis mit digitue_9.mlmodel](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2Ftheo%2FMonographien%2Flinsenmann1877%2Fnew%2Flinsenmann1877.xml)**
* [mack1836](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fmack1836.xml)
* [marheineke1833](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fmarheineke1833.xml) – historische Antiqua
* [moehler1834](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fmoehler1834.xml) – Fraktur
* [neander1836](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fneander1836.xml) – Fraktur
* [oehler1845](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Foehler1845.xml) – Fraktur
* [oehler1872](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Foehler1872.xml) – Fraktur
* [osiander1837](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fosiander1837.xml) – Fraktur
* [palmer1839](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fpalmer1839.xml) – Fraktur
* [sack1836](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fsack1836.xml) – Fraktur
* [schlatter1896](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fschlatter1896.xml) – Fraktur
* [schmid1852](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fschmid1852.xml) – Fraktur
* [steudel1814](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fsteudel1814.xml) – Fraktur
* [steudel1823](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fsteudel1823.xml) – historische Antiqua
* [steudel1831](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fsteudel1831.xml) – Fraktur
* [steudel1832](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fsteudel1832.xml) – Fraktur
* [steudel1837](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fsteudel1837.xml) – Fraktur
* [storr1803](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fstorr1803.xml) – Fraktur
* [strauss1839](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fstrauss1839.xml) – Fraktur
* [strauss1848](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fstrauss1848.xml) – Fraktur
* [walz_1976](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fwalz_1976.xml) – Schreibmaschine, **Nachtraining sinnvoll**
* [weiysaecker1877](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fweiysaecker1877.xml) – kursiv, **Nachtraining durchgeführt, [neues Ergebnis mit digitue_15.mlmodel](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2Ftheo%2FMonographien%2Fweiysaecker1877%2Fnew%2Fweiysaecker1877.xml)**
* [zeller1871](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fzeller1871.xml) – Fraktur
* [zeller1880](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMonographien%2FMETS%2Fm.text%2Fzeller1880.xml) – Fraktur

#### Zeitschriften (Auswahl)
* [agtck_1833_04](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fagtck_1833_04.xml) – Fraktur
* [akzs_1862](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fakzs_1862.xml) – Fraktur
* [akzs_1871](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fakzs_1871.xml)
* [artl_005](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fartl_005.xml) – Fraktur
* [artl_009](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fartl_009.xml)
* [artl_018](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fartl_018.xml)
* [artl_040](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fartl_040.xml)
* [artl_062](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fartl_062.xml)
* [artl_064](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fartl_064.xml)
* [artl_066](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fartl_066.xml)
* [dzcw_1850](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fdzcw_1850.xml) – Fraktur
* [dzcw_1851](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fdzcw_1851.xml)
* [dzcw_1852](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fdzcw_1852.xml)
* [dzcw_1853](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fdzcw_1853.xml)
* [dzcw_1854](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fdzcw_1854.xml)
* [dzcw_1855](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fdzcw_1855.xml)
* [dzcw_1856](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fdzcw_1856.xml)
* [dzcw_1857](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fdzcw_1857.xml)
* [dzcw_1858](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fdzcw_1858.xml)
* [dzcw_1859](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fdzcw_1859.xml)
* [dzcw_1860](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fdzcw_1860.xml)
* [dzcw_1861](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fdzcw_1861.xml)
* [jdth_1856](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fjdth_1856.xml) – Fraktur
* [jpth_1875](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fjpth_1875.xml) – historische Antiqua
* [jthkr_1806_01_01](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fjthkr_1806_01_01.xml) – historische Antiqua
* [kath_1823_009](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fkath_1823_009.xml) – Fraktur
* [kath_1826_022](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fkath_1826_022.xml)
* [kath_1832_046](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fkath_1832_046.xml)
* [kath_1833_049](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fkath_1833_049.xml)
* [kath_1841_080](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fkath_1841_080.xml)
* [kath_1851_004](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fkath_1851_004.xml)
* [kath_1864_011](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fkath_1864_011.xml)
* [kath_1877_038](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fkath_1877_038.xml)
* [kath_1880_043](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fkath_1880_043.xml)
* [kath_1907_035](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fkath_1907_035.xml)
* [litrdsch_1884](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Flitrdsch_1884.xml) – Fraktur
* [stml_1890_039](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fstml_1890_039.xml) – Fraktur
* [thjbt_1842](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fthjbt_1842.xml) – Antiqua
* [thlb_001_1880](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fthlb_001_1880.xml) – Fraktur
* [thlblb_1866](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fthlblb_1866.xml) – Fraktur
* [thlz_007_1882](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fthlz_007_1882.xml) – historische Antiqua
* [thlz_008_1883](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fthlz_008_1883.xml)
* [thlz_009_1884](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fthlz_009_1884.xml)
* [thlz_010_1885](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fthlz_010_1885.xml)
* [thlz_011_1886](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fthlz_011_1886.xml)
* [thlz_012_1887](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fthlz_012_1887.xml)
* [thq_1819](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fthq_1819.xml) – Fraktur
* [thstkr_1828](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fthstkr_1828.xml) – Fraktur
* [tzth_1828_01](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Ftzth_1828_01.xml) – Antiqua
* [tzw_1813_01](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Ftzw_1813_01.xml) – Fraktur
* [zlthk_1840](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzlthk_1840.xml) – Antiqua
* [zpk_1844_07](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzpk_1844_07.xml) – Fraktur
* [zpk_1844_08](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzpk_1844_08.xml)
* [zpk_1851_22](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzpk_1851_22.xml)
* [zpk_1852_24](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzpk_1852_24.xml) – Fraktur
* [zpk_1855_29](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzpk_1855_29.xml)
* [zpk_1857_34](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzpk_1857_34.xml)
* [zpk_1869_58](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzpk_1869_58.xml)
* [zpk_1871_62](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzpk_1871_62.xml)
* [zpk_1872_64](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzpk_1872_64.xml)
* [zpk_1874_68](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzpk_1874_68.xml)
* [zpk_1875_70](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzpk_1875_70.xml)
* [zpkt_1832_01](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzpkt_1832_01.xml) – Fraktur
* [zth_1843_10](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzth_1843_10.xml) – Fraktur, s/w
* [zth_1849_21](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fdigitue%2Ftheo%2FMETS%2Fzth_1849_21.xml)

### DigiTue
* [AhI8_qt](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2FAhI8_qt.xml) – Wiegendruck, Latein und Deutsch (1498)
* [Bd231_qt_1](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2FBd231_qt_1.xml)
* [Eg1596](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2FEg1596.xml)
* [Fc271](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2FFc271.xml)
* [FoIII926_02](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2FFoIII926_02.xml)
* [FoXXIX53](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2FFoXXIX53.xml)
* [JfI155](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2FJfI155.xml)
* [Jk2_qt](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2FJk2_qt.xml)
* [KeXXI21](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2FKeXXI21.xml) – Fraktur (1791)
* [LXVI119_qt_1](https://dfg-viewer.bib.uni-mannheim.de/index.php?id=2&tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F%7Estweil%2Fdigitue%2FMETS%2FLXVI119_qt_1.xml)
