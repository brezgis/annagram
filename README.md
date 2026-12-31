<div align="center">

# annagram

annagram is a tiny character-level language model of Anna. It is trained on her own writing and runs entirely in the
browser.

**Talk to it at [gram.brezgis.com](https://gram.brezgis.com).**

<img src="docs/demo.webp" alt="A pixel portrait of Anna talks one letter at a time into a speech bubble, then continues the phrase &quot;a frog walks into&quot;" width="100%">

</div>

A pixel puppet of Anna talks one letter at a time. Faint letters are guesses, dark ones come from a longer stretch of her
writing, and pink ones are things she types all the time.

- Press space, click `[rand]`, or poke the portrait to make her talk.
- Type in `[given]:` and she will continue your words.
- Move the `[n]:` slider to set the n-gram size, from 1 (letter soup) to 10 (the default).
- Hover over a letter to see why it was picked.

## How it works

The model is an interpolated Kneser–Ney n-gram model over characters. At order 10 it conditions on the last 9 characters.
It is trained on about 129,000 words of Anna's messages to coding agents (Claude Code, Codex and Antigravity), her notes,
and her blog posts. To pick each letter it counts what she has typed after the current context, then backs off to shorter
contexts and blends the counts, so it never runs out of options.

The training text itself isn't published, only the model. Before training, names, links, and anything personal were
scrubbed (the black bars are what got redacted), and long sequences she only wrote once were pruned. The page also refuses
to quote her eight words in a row. It checks against hashes of her 8-word phrases in `models/novelty.json`, not the phrases
themselves.

## Run it

There is no build step, so any static server will do.

```sh
git clone https://github.com/brezgis/annagram.git
cd annagram
python3 -m http.server 8000
# open http://localhost:8000
```

| File | What it holds |
|---|---|
| `index.html`, `style.css`, `app.js` | the page, the puppet, and the shimmering title |
| `engine.js` | Kneser–Ney sampling and the novelty guard, with no DOM, so it also runs in Node |
| `models/char.json` | the trained model, as n-gram counts per context |
| `assets/` | the pixel portrait, the logo, and the favicons |

## Licence

The code is [MIT licensed](LICENSE). The licence does not cover Anna's portrait or the model trained on her writing.
