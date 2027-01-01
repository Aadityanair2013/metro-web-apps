# Metro web apps

Small apps and games in the flat, typographic style of Windows Phone: large light type, one accent colour, live tiles, and motion that turns around the left edge of the screen.

Each app is a single HTML file with no libraries and no build step. Open any of them in a browser to run it. `index.html` is a start page that links to all three. Apart from the web font, everything works offline.

| App | What it is |
|---|---|
| [Word field](word-field.html) | Swipe across a 4 × 4 letter grid to find words against the clock |
| [Flip](flip.html) | Turn tiles and their neighbours until the board is one colour |
| [Physics live tiles](physics-live-tiles.html) | A physics revision start screen with formulas and a short quiz |

## Word field

A word-finding game on a 4 × 4 grid. Swipe across touching letters to spell words of three letters or more.

- Timer of 1, 2 or 3 minutes, or none
- Hint switch: after 8 seconds without a word, letters of a hidden word are outlined one by one. A hinted word scores half
- One science word hidden in every round, with a clue, worth double
- Rotate button that turns the board a quarter turn
- Daily puzzle: the same board for everyone on the same date, with a score to share
- Sounds and vibration for links, correct words and wrong words (vibration needs a browser that supports it, such as Chrome on Android)
- Keyboard: type a word and press Enter; left and right arrows rotate the board

To change the timer choices, hint delay or science words, edit the section marked `EDIT HERE` in `word-field.html`.

### Word list

About 86,000 English words from SCOWL by Kevin Atkinson, through the `wordlist-english` npm package, with unsuitable words filtered out. See [WORDLIST-COPYRIGHT.txt](WORDLIST-COPYRIGHT.txt).

## Flip

A tile-turning puzzle based on the classic "Lights Out" idea. Tapping a tile turns it and some of the tiles around it. Make the whole board one colour, in as few moves as possible.

- 60 levels on boards from 3 × 3 to 5 × 5, in five groups with three turning rules: neighbours, corners, and rows and columns
- The fewest possible moves are worked out for every board, and every board can be solved
- Undo, hint and restart
- Daily board, the same for everyone on the same date, and endless random boards
- Sounds and vibration, light and dark themes, six accent colours

To change the levels, edit `CHAPTERS` at the top of the script in `flip.html`.

## Physics live tiles

A physics revision start screen made of live tiles. The tiles turn over by themselves to show formulas, constants, the date and the time.

- Chapters: motion, force, energy, electricity, light, waves and heat
- Common physical constants
- A five-question quiz with reasons for each answer
- Press and hold a tile to resize or unpin it
- Light and dark themes, and a choice of accent colours

To change the formulas, constants or quiz, edit the section marked `EDIT YOUR CONTENT HERE` in `physics-live-tiles.html`.

## Shared design

- Segoe UI, falling back to Open Sans, in light weights and lowercase headings
- Black background with an optional light theme, and one accent colour
- No gradients, shadows or rounded corners on tiles
- Live tiles that flip, slide, peek or turn in small squares, one at a time
- Turnstile page changes, tilt on press, and support for reduced motion
- App bar with circled icons; "..." shows the labels and a menu

Settings and scores are saved in the browser on each device. Nothing is sent anywhere.

These are independent projects, not connected with or endorsed by Microsoft.
