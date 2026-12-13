# Summit: a GRE vocabulary expedition

A browser game for learning GregMat's 38 GRE vocabulary groups (1,112 words). Rarer words climb higher.

## What's inside

- **Practice sets**: Sentence Equivalence, Text Completion and In-context questions, limited to the groups you choose, with Standard or Hard difficulty.
- **The trail**: 38 camps, one per group. Survey a group with flashcards, then cross the ridge: every word is tested once (meaning, context or correct usage). Score 80% to plant the flag.
- **Learn words**: a definition, an example sentence, roots and etymology for every word.
- **Crevasse and Difficult list**: automatic review of missed words, plus your own starred list.
- **Progress ring**: words conquered from cleared camps.

## Progress and names

Each player's progress and name are saved in their own browser, using local storage. To move progress to another device, use **Copy backup code** on the home screen, then **Restore from code** on the other device. Progress is merged, so nothing is lost.

## Files

- `index.html`: the whole game.
- `words.json`: words, definitions, example sentences, tags, roots and GRE-style questions.

## Run it locally

Opening `index.html` straight from the disk won't load `words.json`. Serve the folder instead:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Credits

Word lists and group structure: GregMat (gregmat.com). Definitions, example sentences and questions were written for this game. Word rarity comes from the [wordfreq](https://github.com/rspeer/wordfreq) project.
