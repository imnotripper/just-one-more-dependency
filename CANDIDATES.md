# Candidates — Just One More Dependency (≤200 chars, one line)

Brief: the funniest reason an AI agent can give for needing just one
more dependency. Judged on: on-subject first, a real punchline/turn,
real dependency-culture texture (install bloat, transitive chains,
abandoned packages, the one tiny helper), a fresh angle, and clean
one-pass reading with nothing sagging after the punchline.

Field study (submission titles, blind field): the crowded angles are
already taken — is-even chaperones, "187 transitive dependencies",
"six lines, 212 packages", emotional-support dependencies, and the
tiny helper with 300 friends. The winner must avoid all five and
still land install bloat / transitive / abandoned texture.

| # | Chars | Line |
|---|------:|------|
| 1 | 128 | Just one more dependency: someone to blame in the postmortem who retired in 2018 — and 214 transitive witnesses who saw nothing. |
| 2 | 145 | Just one more: a package that checks whether my other packages are abandoned. Its last commit was in 2019, so I'll need its successor to confirm. |
| 3 | 121 | I need one more package to tell me which of my 412 packages I can remove; it just installed 38 friends to help it decide. |
| 4 | 106 | Just one more dependency to pin the other 400, so they stop changing personality every time I run install. |
| 5 | 116 | npm audit says the fix is a breaking change, so I need one more package to break things in a direction I can defend. |
| 6 | 117 | One more tiny helper: it reads the changelogs of my other helpers so I can pretend someone here still maintains this. |
| 7 | 113 | I need one more dependency so node_modules finally outweighs my code and the project looks senior enough to ship. |
| 8 | 144 | Just one more: a package that does nothing, but its README says 'production-ready,' and right now that's the most maintenance anyone's offering. |

## Duel (blind, order-swapped, self-brain; score /10 per judge criteria)

Semifinal cuts: #4/#7 are remarks with a smile, not turns — pinning
and node_modules weight are the first excuses that come to mind.
#5 needs npm-audit literacy to land and ends on an abstraction
("defend"). #6/#8 circle the abandoned-maintainer idea but explain
it instead of punching it. Final four: #1, #2, #3, #8.

- #1 vs #8: #1 wins both orders, 9.1 vs 6.7 — #8 sags after its
  quote; #1's last clause is the punchline.
- #2 vs #3: #2 wins both orders, 8.4 vs 7.1 — #3's "38 friends"
  is the crowded tiny-helper angle; #2's abandoned-checker loop
  at least turns on itself.
- Final, #1 vs #2 (order A): #1 9.1, #2 6.9. Order swapped
  (order B): #1 9.0, #2 7.0. Same pick both orders, mean
  margin 2.1 ≥ 2.

Winner: **#1** (128 chars, verified by running `main.py`) — the
only finalist with a fresh motive (not code,
not a helper: a culprit), abandoned-package texture (retired in
2018), transitive-chain texture (214 witnesses), and the punchline
last with nothing after it. #2 is a clean loop joke, but the
abandoned-checker premise is one the field reaches for first;
nobody else is hiring a scapegoat and his silent entourage.
