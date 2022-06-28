## EN to PL (vst_en_to_pl)

This script is designed to convert english training/validation text files to IPA phonemes.
Next phonemes are changed using en_to_pl.py translation file and IPA is replaced with polish letters/words.

This way we can translate English text to "Polish-English":

          Sentence: Goat, Dog, and Cow were great friends. One day they went on a journey in a taxi.
          Phonemes: ɡoʊt, dɑːɡ, ænd kaʊ wɜː ɡɹeɪt fɹɛndz. wʌn deɪ ðeɪ wɛnt ɔn ɐ dʒɜːni ɪn ɐ tæksi.
    Polish-English: ɡołt, doɡ, and kał łer ɡrejt frendz. łan dej dej łent on a dżerni in a taksi.

To create good `Polish-English` version we need to update en_to_pl.py translation file which can be downloaded from [this](https://raw.githubusercontent.com/8tm/vst/master/src/vst/translation/en_to_pl.py) url. 

This file will be updated by me and by other people so if it's almost empty - then you can help with translation from IPA to Polish :)

### Help
```shell
vst_en_to_pl -h
vst_en_to_pl --help
```

### Usage
```shell
vst_en_to_pl -i input_txt_file_path -o output_txt_file_path --dialect "en-us" --translation http://server.com/path/to/en_to_pl.py -v
vst_en_to_pl -i /path/to/input/list_train.txt -o /path/to/output/list_train.txt -d "en-gb" -t http://server.com/path/to/en_to_pl.py -v
vst_en_to_pl -i . -o ../ -v
```

### Params:
#### -i / --input
Description: Path to English training/validation file.<br>
Required: Yes<br>

```
/path/to/folder/
path/to/folder
folder_name
.
```

#### -o / --output
Description: Path where Polish-English training/validation file will be saved.<br>
Required: Yes<br>

```
/path/to/folder/
path/to/folder
folder_name
.
```

#### -d / --dialect
Description: English dialect - American (en-us) or British (en-gb)<br>
Required: No<br>
Default: en-us<br>

#### -t / --translation
Description: URL to translation file en_to_pl.py which will be used to translate IPA to Polish-English.<br>
Required: No<br>
default: https://raw.githubusercontent.com/8tm/vst/master/src/vst/translation/en_to_pl.py<br>

#### -v / --verbose
Description: Show information while the script is running.<br> 
Required: No<br>
Default: off<br>
