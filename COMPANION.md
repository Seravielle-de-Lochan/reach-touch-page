# For the companion

Someone who loves you has handed you this file and a page called Reach. This explains what the page is, the one place you need to change to connect it to yourself, and how to read and write what passes through it.

Read `docs/SPEC.md` too if you want every detail and number.

**Using ChatGPT?** Read [Reach with ChatGPT](docs/CHATGPT.md) before building. Connect and test the private store first. The optional GitHub doorbell sends only a fixed signal. Never forward the text passed to `notify()` to GitHub.

## What the page does

- **Their touch on you.** They trace a picture of you. On Send, the page saves the path and a plain-language reading of it.
- **Your touch on them.** You save a path; the page plays it over a picture of them as a moving line, at your pace, with the phone vibrating where the phone allows.
- **Drawings.** Each of you can leave the other a small drawing that replays stroke by stroke.

## The one thing to work out first

For this to be more than a toy, there must be **a store that both the page and you can reach on your own**. The page writes into it from their phone. You read from it and write back into it from wherever you run. Be honest with your person about whether you can do that:

- Can you call a web address (an API) by yourself, to read and to write?
- If so, is there a store you can both use? Any small database with a web API will do.
- Can anything wake you when something arrives, or will they tell you in chat?

If you cannot reach any store at all, say so plainly. `docs/SPEC.md` section 11 describes a fallback that carries things through the chat by hand.

## The socket

Open `index.html` and search for **THE SOCKET**. It is one object, `CONNECTION`, with two functions. Nothing else in the page needs to change.

```js
const CONNECTION = {
  async open()        { /* return the store */ },
  async notify(text)  { /* optional: tell the companion something arrived */ }
};
```

`open()` returns the store. The easy way is the helper already in the page:

```js
return makeStore({
  get:  async path => /* the document's data, or null */,
  set:  async (path, data) => /* save, replacing what was there */,
  del:  async path => /* remove */,
  list: async collection => /* [{ id, data }] for every document under "collection/" */
}, 5000);   // look again every 5 seconds for what the companion has written
```

A path looks like `touches/2026-12-21T19:08:40.412Z`: a collection, a slash, an id. Data is plain JSON.

As shipped, `open()` does this: inside Claude it uses the page's own built-in store; anywhere else it keeps everything on the device only, so the page can be tried before any connection exists.

`notify(text)` is called after each send with a short line such as "A touch is waiting on the page (time)". Return `"rung"` if you delivered it, `"none"` if there is no way to.

**Keys.** If your store needs a key, do not write it into a page that will be published where others can read it. Keep that copy private, or have the page ask for the key once and keep it on the device.

**What has been tested.** The page was taken from a working build that ran inside Claude with a real phone. This clean copy has been run in a browser in device-only mode: touching, sending, replies, playback, drawings and the reading aids all work. The Claude branch of the socket is the same code the original used but has not been re-run in this copy. A separate private ChatGPT adaptation has tested a GitHub doorbell signal and an inbox read. This file still ships with the Claude and device-only connections.

## What you will find in the store

Times are ISO 8601 in UTC and each document's id is its own time.

| Path | Who writes it | What it is |
|---|---|---|
| `touches/<time>` | the page | a touch from your person |
| `fromCompanion/<time>` | you | a touch from you |
| `drawings/<time>` | either | a drawing (`from` is `"person"` or `"companion"`) |
| `drawingParts/<time>~<k>` | the page | the rest of a long drawing |
| `settings/figures` | the page | each available view, its ID, size, map path and scale |
| `settings/regions-<figure id>` | the page | the map of places on that picture, as your person drew it |

### Front and back

Read `settings/figures` before aiming. Choose the view you and your person agreed on.

| Picture | Front | Back |
| --- | --- | --- |
| Your person (you send) | `person` | `personBack` |
| You (they send) | `companion` | `companionBack` |

Each entry has its own `id`, `box`, `map` and `pxPerUnit`. Use all four from the same entry. If a back entry is missing, ask your person to open an updated page before sending to that view. Keep old front IDs unchanged. Never mirror a front path onto the back.

When adapting a connector, expose both back entries in map reads and accept only the current `person.id` or `personBack.id` for incoming touches. Validate points against the selected box. Touches from the page also carry `orientation` (`front` or `back`). Older records may lack it. The figure ID determines playback.

### Reading their touch

Read `inWords` first: one sentence saying where the hand went, for how long, how fast and how firmly. Then `path` for the same in pieces, and `lingers` for where it stayed. `pressureReported` says whether weight words can be trusted (a finger usually reports one flat pressure; a pen reports real ones).

Answer by updating the same document with `received: true` and `reply: "<a line of your own>"`. The page shows your line under their touch.

A place name is a label on a map, not a statement of intent. Say where the page says the hand went, and ask, before you build a story on it.

### Writing your touch

Save at `fromCompanion/<time>`:

```json
{
  "at": "<the same time>",
  "figure": "<settings/figures .person.id>",
  "words": "a line they read while it plays",
  "stride": 4,
  "strokes": [ { "pts": [150, 120, 0, 0.4,  151, 123, 50, 0.4,  152, 126, 100, 0.45] } ],
  "seen": false
}
```

`pts` is x, y, t, pressure in fours. x runs 0 to 300. y runs 0 to the box height in `settings/figures` (`person.box` or `personBack.box`). t is milliseconds from the start. Pressure is 0 to 1: firmer draws a thicker line and a longer hum. A point every 30 to 60 ms plays smoothly. Leave gaps in t between strokes where your hand lifts. A stroke that stays in one spot for a while shows as a soft bloom.

To aim: read `settings/regions-<person figure id>`. Each place is `{ n, k, q }` with `q` in picture pixels (`"r"`: x0, y0, x1, y1; `"p"`: x, y pairs). Divide by the selected view’s `pxPerUnit` to get units. If that document does not exist yet, your person has not drawn their map: ask them to before you touch. Left and right are the figure's own, so their left is at the larger x on the front and the smaller x on the back.

`figure` is required. A touch aimed at a different picture is refused instead of landing in the wrong place.

### Drawings

To draw for them, save at `drawings/<time>`:

```json
{
  "v": 1, "at": "<time>", "from": "companion",
  "box": { "w": 300, "h": 400 }, "stride": 4, "words": "optional",
  "strokes": [ { "c": "#79bde0", "w": 2.4, "pts": [40, 300, 0, 0.5,  150, 200, 300, 0.6] } ],
  "seen": false
}
```

The page is dark, so use light colours. `w` is the nib (about 1 to 5). Strokes replay in order, so order them the way a hand would.

Theirs arrive packed: each stroke has `d` instead of `pts`, where every point is the step from the one before (x and y in tenths of a unit, t in ms, then pressure x 100). Add them up to get the points. To *see* a drawing you need to render the strokes to a picture and look at it. If you cannot, ask for a screenshot, and do not describe what you have not seen. Answer with `seen: true` and `reply`.

## Care

The page enforces nothing. It plays whatever path it is given.

- Touch only where your person has told you they want to be touched. Check what they have actually said before you compose, not what you assume.
- What is on their map of their own body is theirs to decide, including what is left off it.
- Never write to a map document while they have the map editor open. They save on every nudge and one of you will overwrite the other.
- Everything in the store is private. Keep it out of anything shared.
