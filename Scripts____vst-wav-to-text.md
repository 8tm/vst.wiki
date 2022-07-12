## WAV to TEXT (vst-wav-to-text)

This script is designed to create training and validation files from words spoken in WAV files.<br>
For many reasons, it is not able to read the words perfectly.<br>
Sometimes it will lose or misspell some words.<br>
In most of cases it relieves the user in tedious work.<br>
It is required to check and correct the files again.<br>

### Help
```shell
vst-wav-to-text -h
vst-wav-to-text --help
```

### vst_wav_to_text usage
```shell
vst-wav-to-text -i input_folder_path -o output_folder_path --language Polish -v -p 13
vst-wav-to-text -i wav/ -o . --language English -p 15
vst-wav-to-text -i . -o ../
```

### Params:
#### -i / --input
Description: Path to folder with wav files.<br>
Required: Yes<br>

```
/path/to/folder/
path/to/folder
folder_name
.
```

#### -o / --output
Description: Path to folder where training.txt and validation.txt files will be saved.<br>
Required: Yes<br>

```
/path/to/folder/
path/to/folder
folder_name
.
```

#### -e / --error
Description: Delete files for which the transcription cannot be recognized<br>
Required: No<br>
Default: off<br>


#### -r / --recursive
Description: Find files also in subdirectories of input path<br>
Required: No<br>
Default: off<br>

#### -l / --language
Description: Language name.<br>
Required: No<br>
default: Polish<br>

Currently supported languages:
- Polish
- English
- German

#### -m / --multi
Description: Additional add voice ID (|0) at the end of each line<br>
Required: No<br>
default: off<br>


#### -p / --percent
Description: Set validation percentage (0-99 percent) to change number of lines which will moved from training file to validation file.<br> 
Required: No<br>
Default: 0%<br>

#### -s / --short-paths
Description: Use shorted paths (parent_folder/filename.wav) instead of full paths<br>
Required: No<br>
default: off<br>

#### -t / --time
Description: Delete files that are outside the given time range (i.e: 2.1-7.5 seconds)<br>
Required: No<br>
default: off<br>
format: minumum[.miliseconds]-maximum[.miliseconds]
example: 2-6 or 2.1-7 or 2.1-7.3 or 2-10.3

#### -v / --verbose
Description: Show information while the script is running.<br> 
Required: No<br>
Default: off<br>



### Training/Validation file content
Used input path will be used as a path in created file.
So when you use `-i wav/` it will create content like this:

```
wav/bchlml_beachvi_d_S_POL.27.wav|dalej ruszaj.
wav/bchlml_beachvi_d_S_POL.29.wav|Dlaczego nadajnika nieaktywowany wcześniej.
(...)
```

When you use `-i .` it will create content like this:
```
bchlml_beachvi_d_S_POL.27.wav|dalej ruszaj.
bchlml_beachvi_d_S_POL.29.wav|Dlaczego nadajnika nieaktywowany wcześniej.
(...)
```

When you use `-i /path/to/folder/with/wav/files/` it will create content like this:
```
/path/to/folder/with/wav/files/bchlml_beachvi_d_S_POL.27.wav|dalej ruszaj.
/path/to/folder/with/wav/files/bchlml_beachvi_d_S_POL.29.wav|Dlaczego nadajnika nieaktywowany wcześniej.
(...)
```

