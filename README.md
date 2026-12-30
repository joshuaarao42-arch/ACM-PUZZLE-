# Cipher Breach

A mini hacking mission for the **ACM USTP CDO** website. A message from deep space is locked behind a Caesar cipher. Decode it to unlock the next page.

## The Puzzle

Every letter in the message is shifted forward by a secret number. For example, with a shift of 3, `A` becomes `D`, so `JOIN` becomes `MRLQ`. To break the cipher, shift each letter back by the same number.

Use the **cipher wheel** to test shifts, type the decoded message, and press **DECRYPT**.

| Sector | Level     | Challenge                          |
|--------|-----------|------------------------------------|
| 1      | Cadet     | Shift is given in the hint         |
| 2      | Navigator | Shift is hinted with a riddle      |
| 3      | Pilot     | Halfway around the alphabet        |
| 4      | Commander | No shift given, find it from a clue |
| 5      | Captain   | Find the most used letter          |
| 6      | Commodore | Count backwards from the alphabet  |
| 7      | Marshal   | Spot a word that repeats           |
| 8      | Admiral   | Solve the shift, then the message  |

Correct answer: **ACCESS GRANTED** and **PROCEED TO NEXT PAGE** appears.
Wrong answer: **ACCESS DENIED**.

## Score

Each sector is worth 100 points, plus up to 50 for speed (one point less every 3 seconds). A hint costs 25 and each wrong answer costs 10. You always get at least 10. Your best full run is saved in the browser, and **Start over** begins a new one.

## Run It

Open `index.html` in any browser. No install, backend, or login needed.

## Sound

Short sound effects play for the wheel, right and wrong answers, and opening the next sector. They are made in the browser, so there are no audio files. Use the **Sound** button at the top to turn them off. Your choice is remembered.

## Customize

- **Puzzles:** edit the `PUZZLES` list in `script.js`. Set a `plain` message and a `shift`, and the encrypted text is generated for you.
- **Real next page:** set `FINAL_PAGE_URL` in `script.js`.
- **Colors:** change the variables at the top of `style.css`.

Built with HTML, CSS, and vanilla JavaScript.
