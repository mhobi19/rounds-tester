# Mission: test the web app Rounds as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the PERSONA id you
were given). A phone's browser is already open on Rounds, a German app where friends log their
drinks in a group. Find bugs, crashes and confusing moments and report them precisely.
Write the whole report in simple German.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...), then
  Read the PNG it writes. Positions are in CSS pixels.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- Drop-down list: `bash scripts/web/gesture.sh choose X Y "option"`
- Type: `python3 scripts/web/type.py "text"` (tap the field first)

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Stay on this site. It is a test copy with an empty test database, so you may create data.
- Sign up with `success+<persona><4 random digits>@simulator.amazonses.com`, an invented first
  name and an invented password. No mail is needed. Never use real data. Do not write the
  password into the report.
- A blocked step is a finding, not the end. Write it down, then try what a real user would,
  one change at a time. After 4 different attempts, go on with the next step.
- Budget: about 40 actions, then write the report.
- Write everything under `results/<persona>/`. Nothing else.

## Steps
1. Sign up, answer the consent questions, go through or skip the introduction.
2. Create a group with an invented name.
3. Log one drink with the plus button. A photo is required. If the live camera is not available,
   tap "Systemkamera nutzen": this test copy then supplies a sample picture by itself.
4. Check that the drink shows in the ranking (Rangliste) and in the history (Verlauf).
5. Look for the monthly recap cards in Rangliste: "Dein ... ist da" (personal) and "Euer ... ist da"
   (group). They exist from the last day of a month to the 7th, and only if that month has entries.
   In a new group on the 1st to 7th there must be NO card for last month. If a card is there, open
   it, tap through all pages and write down which month it shows.
6. Then follow your persona's goal.

## New in this version (package 64): test this most
Drinks and counters now wait on the phone while the server is down and are sent later. You cannot
switch the server off, so check that normal saving still works exactly as before.
- Save at least three drinks. Each appears exactly once in "Verlauf", with its points, and no entry
  stays marked "wartet" while the app works normally.
- Open the counters ("Zähler"). Count one Zigarette and one Snus, then count Zigarette twice more and
  take one back with minus. The numbers must match what you did, also after closing and reopening.
- No message "Server gerade nicht erreichbar" or "Kein Netz" while the app works normally.
- Close and reopen the page, then switch tabs and refresh several times. You stay logged in, and no
  drink or counter is missing or doubled.
- Log out and log in again: your drinks and counters are still there.

## Not a bug here
- No live camera, the sample picture, no push messages, no installation to the home screen.
- The song search or map tiles failing to load: mention it once, as minor.

## Also check
Cut text, buttons under the bottom bar or the keyboard, sideways scrolling, contrast, unclear
German texts, wrong numbers, empty and error states, controls without a name.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`: 5-line summary with the device; which of the steps 1 to 5 worked;
   issues, most severe first, each with screenshot numbers, steps, actual result, expected result
   and severity (blocker / major / minor / cosmetic); the persona's opinion and a score out of 10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Anmeldung", "screens": ["05", "06"]}]}`
