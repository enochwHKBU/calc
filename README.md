# Storybook Sums

A playful, single-page calculator that understands sums written **in English words** and shows the maths, the numeric answer and a spoken-style sentence, in English, French, German or Traditional Chinese.

Everything lives in one static file (`index.html`): no build step, no dependencies beyond a Google Fonts stylesheet.

## Features

- **Natural-language input** – `two squared plus five`, `square root of forty nine minus three`, `half of twenty times three plus four`, `fifteen percent of two hundred`.
- **Words or digits** – `twenty five` and `25` both work, including scales up to trillions.
- **Operations** – plus, minus, times, divided by, mod/modulo, squared, cubed, "to the power of", square root, percent, fractions (half, third, quarter) and `pi`.
- **Brackets** – say "open bracket" / "close bracket" (or "parenthesis").
- **Answer in four languages** – English, French, German and Traditional Chinese; the UI text and the number spelled out in words both switch language.
- **Listen** – reads the answer aloud with the browser's Web Speech API, choosing a matching voice (e.g. `en-GB`, `fr-FR`, `de-DE`, `zh-TW`/`zh-HK`).
- Friendly error messages for empty or unparseable input.

## Run

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

The Listen button needs a browser with speech synthesis support, and the fonts load from Google Fonts (the page still works offline with fallback fonts).

## How it works

Input is tokenised, number words are folded into values, multi-word phrases (e.g. "divided by", "square root of") are mapped to operators, and the result is parsed into an expression tree. That tree is evaluated for the numeric answer and also formatted back into mathematical notation (e.g. `2² + 5`). The answer is then spelled out with per-language number-to-words routines (including French `quatre-vingt` and German compound forms).

## License

Released under [CC0 1.0 Universal](LICENSE).
