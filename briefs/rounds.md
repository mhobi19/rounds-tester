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
5. In Rangliste, open the monthly recaps if their cards are there: "Dein ... ist da" (personal)
   and "Euer ... ist da" (group). They only exist from the last day of a month to the 7th.
   Tap through all pages. With one member, 0 shared evenings is correct.
6. Then follow your persona's goal.

## New in this version (package 57): test this most
- The sheet behind the plus button is new. Type a drink into the search field on top, once
  with a typo (for example "jegermeister" or "caipirina"), pick a hit, change the amount, take the
  photo, save. Is everything you need visible without scrolling?
- Log a second drink through a tile under "Arten", and look at "Eigenes eintragen" with a drink
  that does not exist.
- Expected points: Vodka 4 cl = 3,5, Jägermeister 4 cl = 3,1. Compare the preview in the sheet with
  the points shown after saving and in the ranking. A difference is a major issue.
- The sign-in page was made smaller: is the form visible, is the chosen tab clear?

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
