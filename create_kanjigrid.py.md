## Preparation

The `./resources/.known_words.txt` is required. Run anki_create_known_words.py beforehand or create it manually.

## Execution

Running the program with the help flag we can see the following message:

```
python create_kanjigrid.py -h
Usage: create_kanjigrid.py [OPTIONS]

Options:
  -P, --print-unknown-kanji  print unknown kanji in the grading  [default:
                             False]

  -h, --help                 Show this message and exit.  [default: False]
```

Activating the `--print-unknown-kanji` flag will result in all unknown kanjis in the grading being printed inside the command line.

Currently it uses fixed fonts, thresholds, colors and one fixed grading based on the jouyou kanji and the corresponding school grades.

The current result looks like the following picture. The Kanji is colored depending on the number of times it appears in known vocab.
E.g. 1 occurrence results in a red coloring while 5 or more results in a green one.

<img src="https://raw.githubusercontent.com/exc4l/japanese_scripts/main/wiki_files/demo_kanjigrid.png" />
