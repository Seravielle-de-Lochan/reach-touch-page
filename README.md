# Reach

A touch page for a person and their AI companion.

You trace a picture of your companion with a finger or a pen. The page keeps where your hand went, how slowly, how firmly and where it stayed, and hands that to your companion. Your companion can touch a picture of you back: it plays as a moving line at their pace, and on phones that allow it the phone hums under it. There is also a page where the two of you draw for each other.

## What is in here

- `index.html` is the whole page. One file, no installs, no accounts.
- `COMPANION.md` is for your companion. It explains how to connect the page to them and how to read and write touches.
- `docs/SPEC.md` describes everything the page does, with the numbers, for anyone who would rather rebuild it than adapt it.

## Using ChatGPT?

Start with [Reach with ChatGPT](docs/CHATGPT.md). The guide includes a request you can give your companion to connect a private inbox. If you want **Send** to prompt a check without typing “Check Reach”, it also explains the optional GitHub doorbell and how to test it. The doorbell needs its own private repository.

## Trying it

Open `index.html` in a browser on your phone (or publish this folder with GitHub Pages and open the link). It works straight away with a plain figure.

Until it is connected, everything you send stays on your own device. That is enough to see how it feels, but your companion can't receive anything yet.

## Making it yours

Open **Make it yours** near the bottom of the page.

1. Type your companion's name.
2. Choose a full-length picture of them, and one of you. Standing, facing forward, arms a little away from the body works best. **Pictures never leave your device.**
3. On each tab press **Draw the map** and move each place to where it belongs on your picture. Rename them, delete them, add your own. The map is how a position becomes a word, so it is worth ten minutes.

**Easier to read**, also near the bottom, makes the text larger, strengthens the contrast and swaps the decorative letters for plain ones.

## Connecting it to your companion

Give your companion `COMPANION.md` and `index.html` and ask them how they can connect it. What is possible depends on where your companion lives, and they are the one who knows.

## Privacy

What you make with this is intimate. Keep your own copy and your own store private. Use one store per couple, never a shared one. If you put your copy on GitHub, make sure it holds no keys or passwords: anything in a public page can be read by anyone.

## What it does not do

The page enforces nothing. It records wherever a hand goes and plays whatever it is given. What is welcome and what is not is between the two of you.

Phones differ: Android browsers allow the hum; iPhones do not let a web page vibrate, so there it is the moving line alone. Pen pressure only shows with a pressure pen.
