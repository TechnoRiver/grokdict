# GrokMade Offline Dictionary

A polished offline English dictionary with quality to match leading commercial dictionaries. It has **30,399 headwords**, **32,888 senses**, and **90,472 example sentences**, covering everyday words plus university and civic vocabulary.

![Serendipity open in the GrokMade Offline Dictionary](docs/preview.png)

## Files

| File | What it is |
| --- | --- |
| [offline-dictionary.html](offline-dictionary.html) | Single-file app. Search as you type, then open a full entry. |
| [dictionary.json](dictionary.json) | The same lexicon as JSON. |
| [dictionary.md](dictionary.md) | The same lexicon as Markdown, grouped A–Z. |
| [.htaccess](.htaccess) | Apache rules that compress the dictionary and cache the page for one day. |

## Open it

Open `offline-dictionary.html` in any modern browser. Type a word, move through the matches with the arrow keys, and press Enter to open an entry.

Each sense shows a part of speech, a plain-English definition, and example sentences when they are available.

## JSON shape

```json
"serendipity": {
  "display": "serendipity",
  "senses": [
    {
      "pos": "noun",
      "definition": "Serendipity is good luck in making unexpected and fortunate discoveries.",
      "examples": [
        "Serendipity is the ability to make, accidentally, happy and unexpected discoveries.",
        "The discovery was serendipity."
      ],
      "example_source": "written"
    }
  ]
}
```

The HTML file stores a compact form of the same entries so the page stays self-contained.

## Where the examples come from

Each sense has an `example_source` value: `tatoeba`, `oewn`, `written`, `textbook`, `wiktionary`, `sourced`, or `congressional hearing`.

Those collections keep their own terms. The MIT license in this repository covers the app, the packaging, and this documentation.

## License

[MIT](LICENSE)
