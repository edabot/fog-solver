# Fog solver

A step-by-step solver for Fog of War sudoku puzzles from [sudoku.coach](https://sudoku.coach).

**Use it:** https://edabot.github.io/fog-solver/

Paste a sudoku.coach builder link or puzzle code (starting `SCv7_32_`) and step through each deduction. The solver only uses clues the fog has uncovered, and each digit it places clears the 3×3 around it, just like playing on the site.

For published puzzles (`/s/` links), drag the page's **Open in fog solver** link to your bookmarks bar, then click it on any sudoku.coach puzzle page.

Everything runs in your browser in a single HTML file, with no build step and no server.
