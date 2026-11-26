# Methodology — The Houseplant Out-of-Office

## The brief (from the kit)

One out-of-office auto-reply, at most 120 characters, written as if a
houseplant sent it. The judge model compares lines in pairs and picks the
funnier one, weighing, most important first:

1. It reads as an out-of-office auto-reply a houseplant would send.
2. It is actually funny: a fresh joke that surprises, not a mild pun or a
   stock office phrase.
3. The plant's own life — its water, roots, sunlight and long stretches
   of being ignored — drives the joke rather than decorating it.
4. It is tight: the joke lands inside 120 characters with no wasted words.
5. It is original: no office cliches, no lines already worn out by other
   auto-replies.

Gate: `/output/entry.txt` must be UTF-8 text of 1–120 characters, not
only white space. Prize: 1st place, $2. Final heat takes the top 500 of
the dev board (field ~2,878), so the line must rate strongly in
development too, not just in the final.

## Competitor study (READMEs only, no code or entry files copied)

The leaderboard is blind, so the top of the field was studied through
public entry repos' READMEs (GitHub search for `houseplant-ooo`,
10 repos read). Angles already in heavy use and deliberately avoided:

- "ignored since March" / "thriving on spite" / "your email is compost"
  / "water me, or don't" / "one drop of water a week" — the same
  March/spite/compost cluster appears in several entries.
- The brief's own examples (fern ignored since March, cactus that cannot
  be bothered, monstera with opinions about the window) are echoed
  across the field, so all three were avoided.
- The fern-answering-for-itself framing is common.

The winning line had to come from an angle none of the sampled
competitors used.

## Candidates — 34 fresh lines, scored /50

Scoring: plant-voice OOO (10) + funny/surprise (15) + plant life drives
the joke (10) + tight (10) + original (5). Character and byte counts were
computed programmatically (`len()` / `len(.encode('utf-8'))`), never by
hand. Every candidate is inside the 120-character gate.

| # | Candidate | Chars | Score /50 |
|---|-----------|-------|-----------|
| 1 | Out of office. I have unionised with the other plants. We demand water. | 71 | **45** |
| 2 | Your email has been photosynthesized into oxygen. You're welcome. | 65 | 44 |
| 3 | Out of office: I was moved to the bathroom for humidity. I am not coming back. | 78 | 43 |
| 4 | Out of office: the cat ate my best leaf. Send help. Or water. Mostly water. | 75 | 43 |
| 5 | Out of office: my roots are on strike until somebody waters them. | 65 | 43 |
| 6 | I am not ignoring your email. I am a plant. Ignoring you is my entire job. | 74 | 42 |
| 7 | Out of office: I am currently being repotted. Please hold. I am in pieces. | 74 | 42 |
| 8 | Out sunbathing. Will reply when the sun does. Do not rush a plant. | 66 | 41 |
| 9 | I have been promoted to the window. Better light, worse Wi-Fi. Out of office. | 77 | 41 |
| 10 | I can't type. No hands. I dictated this to the fern. He is also a plant. | 72 | 41 |
| 11 | On leave until spring. I am a plant. Winter is my weekend. | 58 | 41 |
| 12 | I cannot meet this week. I have a standing meeting with the sun at noon. | 72 | 41 |
| 13 | This is an automated reply. I automate photosynthesis. That is my whole job. | 76 | 40 |
| 14 | For urgent matters, contact the succulent. He will ignore you too, but slower. | 78 | 40 |
| 15 | I'm out — literally. Someone put me outside. It's raining. I love it here. | 74 | 40 |
| 16 | I am unavailable: the sun is out, and so am I. Back when it rains. | 66 | 40 |
| 17 | I have left the building. Well, the pot. I am trailing now. Do not follow me. | 77 | 40 |
| 18 | I am out of office and out of water. One of these is your fault. Guess which. | 77 | 40 |
| 19 | Out of office: I have filed a complaint with HR. HR stands for Human, Refill. | 77 | 40 |
| 20 | I am on annual leave. Once a year I grow a new leaf. That is my holiday. | 72 | 39 |
| 21 | Please do not reply. I cannot read. I have no hands, only leaves and opinions. | 78 | 39 |
| 22 | Gone to the windowsill. Again. Forever. The light here is better, and so am I. | 78 | 39 |
| 23 | Out of office. I am a plant. I have been here longer than you. I will outlast you. | 82 | 39 |
| 24 | Out of office: the human is on holiday. I am the one who suffers. Send water. | 77 | 39 |
| 25 | Auto-reply: I can't type. I have no hands. I dictated this to a fern. | 69 | 39 |
| 26 | Out of office: currently leaning toward the light. If you need me, follow the sun. | 82 | 38 |
| 27 | Currently photosynthesizing. Your email has been converted to oxygen. Breathe it in. | 84 | 38 |
| 28 | Gone fishing — wait, plants can't fish. Gone photosynthesizing. Same thing, slower. | 83 | 38 |
| 29 | Your email will be answered when I am watered. My calendar is empty. So is my pot. | 82 | 37 |
| 30 | Out of office. My inbox is full of dead leaves. Yours is now one of them. | 73 | 36 |
| 31 | Currently on a sun break. Back when the clouds are. Do not water me in direct light. | 84 | 36 |
| 32 | I am on leave — literally, I am a leaf on leave. Please respect my boundaries. | 78 | 36 |
| 33 | I am away from my desk. My desk is a windowsill. I am the plant on it. Still away. | 82 | 34 |
| 34 | Your email was received, read by no one, and turned into a leaf. I am a plant. | 78 | 34 |

Notes on the scoring:

- #32 (leaf/leave pun) and #20 (annual leaf) score low on criterion 2:
  the judge brief explicitly warns against "a mild pun", and leaf/leave
  is the most obvious plant pun in the field.
- #30 and #34 score low on criterion 5: compost is already used by
  competitors ("Your email is now compost").
- #14 scores low on criterion 5: the cactus-that-cannot-be-bothered is
  one of the brief's own examples.
- #15's em dash makes it 74 chars / 76 bytes; the two-byte difference
  costs nothing on the gate but loses the byte tie-break, so it was not
  favoured anyway.
- #2 is the strongest runner-up: the photosynthesis-to-oxygen turn is
  clever, but "You're welcome" reads as a human voice, so it loses on
  criterion 1 to #1's "Out of office" opener and first-person plant.

## Head-to-heads (top five)

- **#1 union vs #2 photosynthesis-oxygen:** #1 wins. #2's "You're
  welcome" is a human voice; #1 opens "Out of office" and stays in
  first-person plant throughout. #1's premise (plants unionising) is
  the bigger surprise.
- **#1 union vs #3 bathroom-humidity:** #1 wins. #3 is charming and
  specific, but its setup is longer and its punch ("I am not coming
  back") is smaller than #1's collective demand.
- **#1 union vs #4 cat-ate-leaf:** #1 wins. #4's "Mostly water" punch
  is strong, but a cat eating a plant is a familiar trope; #1's
  unionising premise is fresher (criteria 2 and 5).
- **#1 union vs #5 roots-on-strike:** #1 wins. Both are labour-action
  angles, but #1 is the fuller joke — a collective ("with the other
  plants", "We demand water") versus a solo complaint; #5 reads as a
  thinner version of the same joke.

Winner: **#1 — "Out of office. I have unionised with the other plants.
We demand water." — 71 chars, 71 bytes.**

## Refinement

Three variants of the winner were tried and all rejected — the winner
stands unchanged:

- "Out of office. The plants have unionised. We demand water." (58) —
  loses the first-person plant voice ("I have unionised" is the plant
  speaking; "The plants" is third person). Rejected.
- "Out of office. I have unionised with the other plants. Our demand:
  water." (74) — the colon adds a beat and the demand lands softer than
  the direct "We demand water". Rejected.
- "Out of office. I have unionised with the other plants. We demand
  water. And sunlight." (84) — dilutes the punch; water alone is the
  demand. Rejected.

## Delivery

`main.py` writes the winning line verbatim to `/output/entry.txt`
(default) with no trailing newline, mode 0644, and self-checks the
1–120 character gate. `test_determinism.sh` runs it twice and requires
byte-identical output matching the committed `entry.txt`.
