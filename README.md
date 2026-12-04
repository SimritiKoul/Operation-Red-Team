# Operation Red Team

A cybersecurity break-in game for high school students from the IT & Cybersecurity program at Utah State University Eastern.

**Play:** https://simritikoul.github.io/Operation-Red-Team/

Players are hired by a fictional company, Nimbus Dynamics, to break into its network (Act I, red team) and then defend it (Act II, blue team). Each of the 13 missions shows a realistic clue (a scan, a log, an email, a cloud setting), and the system unlocks only when the player explains the security concept behind it in 1–3 sentences. No programming is required.

Every mission maps to a required course in USU's Networking and Cybersecurity Technical Certificate (TEIT) or Cybersecurity Certificate (TESY).

## Editing

The whole game is the single file `index.html`. The missions are in the `MISSIONS` list near the bottom of the file. Each mission has a briefing, the clue text, the question, the key ideas an answer must include (`groups`), two hints, and an expert answer.

Progress is saved only in each player's own browser; nothing is sent anywhere.
