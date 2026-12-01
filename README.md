# JoaquinLuisGuevarra96.github.io

Quod est superius est sicut quod inferius

A print-media portfolio: masthead front page, projects set as advertisements,
essays set in newspaper columns.

## Preview locally

No build step. From the repo root:

```sh
python -m http.server 4321 --bind 127.0.0.1
```

Then open <http://127.0.0.1:4321/>.

## Editing

- Everything is in `index.html`.
- Portrait: drop your half-body photo at `assets/portrait.jpg` (3:4). The plate
  shows a placeholder caption until that file loads.
- Projects live in the `#advertising` section; essays in `#desk`. The current
  copy is sample text, marked with a `SAMPLE CONTENT` comment in the markup.
- Contact link: the coupon ad points at the GitHub profile. Change it there.
- Each notice and essay has a stable id (`#aster`, `#paperweight`, `#nightshift`,
  `#working-in-public`, `#clean-abstraction`). Open one by URL to show it in the
  focus view; Back closes it and returns focus to the control that opened it. A
  Copy link control on each piece puts that address on the clipboard, and the
  tab title follows the open piece.
