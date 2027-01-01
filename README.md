# Word Play

Word games in a single `index.html`, with no build step.

Play: https://sambayford.github.io/word/

## Games

- **Crossword**: a new puzzle each time from a built-in clue bank. Check answers or reveal a letter. Next skips filled answers.
- **Five**: guess the five-letter word in six tries. Plurals ending in s are not allowed.
- **Letters**: make words of 3 to 9 letters from seven letters, reusing them as often as you like. Bonus (less common) words are highlighted yellow.
- **Spelling**: hear a word and spell it. The word list can be replaced with your own, such as a school list.
- **Stats**: totals and streaks for each game.

## Saving

Progress and stats are kept in this browser’s localStorage (keys start with `word.`). Clearing site data erases them.

## Word lists

From [SCOWL](http://wordlist.aspell.net) by Kevin Atkinson, through the `wordlist-english` npm package (English and Australian), with a child-safe filter.
