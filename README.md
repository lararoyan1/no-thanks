# No Thanks!

Game logic for a match of *No Thanks!* (*No Gracias*), written in Java.

## How it works

On each turn, the current player either:

- **Pays:** puts a chip on the card to pass it.
- **Takes:** keeps the card and the chips on it.

The game only lets the current player act, and only while the match is open. Any player's score can be checked at any time.

## Scoring

Lowest score wins. Each card adds its value, but in a consecutive run only the lowest card counts. Each chip subtracts one point.

## Tests

The implementation and its tests are deterministic. Run the test classes from your IDE.

## Design goals

Meet the design criteria covered throughout the course, with deterministic behavior.
