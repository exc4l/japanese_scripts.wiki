## Preparation

You need to have Calibre on your system. If you don't plan on using Calibre I would recommend the portable version: https://calibre-ebook.com/download_portable

After that you need to add the Calibre folder to your path (I should probably just add an argument for it's location).

All set and done.

## Execution

Running the program with the help flag we can see the following message:

```
python convert_ebook_to_mobi.py -h
Usage: convert_ebook_to_mobi.py [OPTIONS]

  Converts ebooks to mobi using calibre's ebook-convert.exe

  Utilizes several threads. The current default value is the cpu thread
  count minus four with a minimum of one.

Options:
  -i, --bookdir PATH     the dictionary which contains the books  [default:
                         LNs/]

  -t, --threads INTEGER  number of threads used for conversion  [default: 12]
  -h, --help             Show this message and exit.  [default: False]
```

This message already explains everything needed. Calibre only uses one thread but utilizes it completetly. Therefore, we can use several threads to speed up the conversion. The script also removes furigana if present via the rt tag. It uses the default mode which could lower the quality of the images but I've found that the conversion takes an unreasonably long time if one tries to get higher resolutions.

Files only get converted if there is no mobi of the same name present.