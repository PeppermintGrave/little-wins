# Little Wins

I made Little Wins, a small diary for the good moments: a kind message, a green build, a finished run. It looks like a black pocket notebook, and you tape your wins into it.

**Try it:** [Little Wins](https://peppermintgrave.github.io/little-wins/)

It’s public, so feel free to use it.

## What you can do

- Drop or paste a screenshot on the book, or use the “+ add a win” frame.
- Add a note to a picture, change its date, or tear it out.
- Open **Aa** to change the name, cover, page style and writing font.
- Back up your wins and restore them from the same menu.

## Where your wins live

Your wins stay in your own browser (IndexedDB). I don’t upload or sync them. Clearing your browser data can erase them, so please back up now and then.

The page does load a font from Google Fonts, and it’s hosted on GitHub Pages.

## A note on dates

I date a picture by the date in its filename, or else the file’s own date, not necessarily the day you add it. Tap the picture to change it.

## Running it on your computer

It’s plain HTML, CSS and JavaScript, with no build step. In the project folder, run:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
