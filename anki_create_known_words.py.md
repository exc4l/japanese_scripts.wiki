## Preparation

The `./resources/anki_cards.txt` is important. It contains the notetypes which my script should check for words and which field exactly. The number is equal to the field number in Anki.
My anki_cards.txt with comments looks like the following:
```python
Audio Cards:1 #check the first field in the notetype: Audio Cards
JapaneseCore-Mining-e333d:1 #check the first field in the notetype: JapaneseCore-Mining-e333d
Mining Cards:1
Jap Grammar:1
```
In Anki the notetype "Audio Cards" looks like this:

<img src="https://raw.githubusercontent.com/exc4l/japanese_scripts/main/wiki_files/anki_notetype.png" />

You can find this overview by clicking Tools -> Manage Note Types -> Select the note type -> "Fields..."\
Or directly in the card browser: Select a note and you should see the "Fields..." button in the top left.

**This means that you need to modify it according to your needs.**


## Execution

Running the program with the help flag we can see the following message:

```
python anki_create_known_words.py -h
Usage: anki_create_known_words.py [OPTIONS]

Options:
  -N, --no-kanjigrid  do not create a kanjigrid  [default: False]
  -u, --user TEXT     Anki profile name  [default: User 1]
  -h, --help          Show this message and exit.  [default: False]
```

"User 1" is the default profile name created by Anki. If you use another profile use the appropriate flag. By default anki_create_known_words.py will execute the main function of create_kanjigrid.py, you can deactivate this by using the `--no-kanjigrid` flag.

When running the script it should look like this:

<img src="https://raw.githubusercontent.com/exc4l/japanese_scripts/main/wiki_files/anki_create_known_words_execution.png" />

As can be seen the script tells us that it found the Anki collection. Then it shows the results that were collected previously and finally the new result. The previous result is saved in a text file in the resources folder as I found it helpful to see the exact difference between the executions. The numbers don't add up due to duplicates.

If you are a morphman user you might find that this count is a good bit higher than your K count. This is due to the difference in counting and me wanting a more comprehensive vocabulary list for the other scripts.

The last line "Used Font: Noto Sans JP" is printed by the create_kanjigrid.py and is the font used for the Kanji Grid. You want to make sure that a japanese font is used.

In total the script creates/modifies three(four) files:
1. .known_words.txt
2. .previous.txt
3. .progress.csv
4. (Kanjigrid_CURRENT_DATE.png)

`.known_words.txt` is just a text file filled with known words. One word per line.

`.previous.txt` is where the script saves the message to print it in the execution.

`.progress.csv` keeps track on how the records change over time. Currently tracks known words and every kanji that occurs in the known words.
```
Index,Date,Time,Words,Kanji
0,19/10/2020,12:16:01,4051,1412
1,20/10/2020,08:00:53,4059,1414
2,20/10/2020,09:34:20,4059,1414
3,21/10/2020,17:49:20,4065,1417
```

`Kanjigrid_CURRENT_DATE.png` is explained in the create_kanjigrid.py section.