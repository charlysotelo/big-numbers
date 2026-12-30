# How big are big numbers?

A one-page web app that shows a young child how big numbers are. Little squares pop in on a grid, from 1 up to 100,000, and every square stays visible as the view zooms out.

Live: https://charlysotelo.github.io/big-numbers/

## Use it

- **More** (or a tap on the squares) adds squares to reach the next number: 1, 2, 5, 10, 20, 50, 100, 200, 500, 1,000 … 100,000.
- **Play** goes through the numbers on its own, with a short pause on each one.
- **Back** goes to the number before.
- The **#** button opens *Count up to*: type any number from 1 to 100,000 and the squares count up slowly and stop on exactly that number.
- The squares from the number before stay yellow, so the old number is easy to compare with the new one.
- Each number is shown in words with a short comparison (ten is all your fingers, twenty is fingers and toes).
- Pinch, scroll or drag to look closer at the tiny squares. **See it all** zooms back out.
- The speaker button reads each number aloud with the device's voice.
- The sliders button switches to big jumps after 100 (100, 1,000, 10,000, 100,000).
- The sun and moon button switches between light and dark. The choice is shared with the home page.

## How the squares are laid out

Squares sit in rows of 10, ten rows make a square of 100, ten hundreds make a group of 1,000 (5 × 2), and ten thousands make a block of 10,000. The ten blocks of 10,000 are arranged to fit the screen. Gaps between the groups get wider at each level, so the place-value structure shows at every size. Spacing is snapped to whole device pixels, so even at 100,000 each square keeps its own edge, down to one pixel with a one-pixel gap.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript, no build step). The look matches [charlysotelo.github.io](https://charlysotelo.github.io/).

## Publish with GitHub Pages

A workflow (`.github/workflows/pages.yml`) deploys the site on every push to `main`. In Settings → Pages, set the source to GitHub Actions.
