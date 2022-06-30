## Audio to WAV (vst-audio-to-wav) 

This script was created to convert audio files to WAV format (mono, 22050 Hz).

The script searches for files with the following extensions and converts them to wav format:
 - .aac
 - .ac3
 - .aiff
 - .ape
 - .flac
 - .m4a
 - .mp2
 - .mp3
 - .mp4
 - .ogg
 - .ogx
 - .opus
 - .ts
 - .wav
 - .wma
 - .wv 


### Help
```shell
vst-audio-to-wav -h
vst-audio-to-wav --help
```

### vst_audio_to_wav usage
```shell
vst-audio-to-wav -i input_folder_path -o output_folder_path -v -r -t
vst-audio-to-wav -i wav/ -o . -r
vst-audio-to-wav -i . -o ../output -t
```

### Params:
### Params:
#### -i / --input
Description: Path to folder with audio files.<br>
Required: Yes<br>

```
/path/to/folder/
path/to/folder
folder_name
.
```

#### -o / --output
Description: Path to folder where wav files will be saved.<br>
Required: Yes<br>

```
/path/to/folder/
path/to/folder
folder_name
.
```

#### -r / --recursive
Description: Find files also in subdirectories of input path<br>
Required: No<br>
Default: off<br>

#### -t / --truncate
Description: Truncate the silence<br>
Required: No<br>
Default: off<br>

#### -v / --verbose
Description: Show information while the script is running.<br> 
Required: No<br>
Default: off<br>
