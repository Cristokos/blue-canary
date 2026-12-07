# blue-canary

Redirect page for the printed clue cards of *Last Call at the Blue Canary*, a murder mystery party game.
It holds no game content.

- `?h=192.168.1.5:8080` (the host tablet's join code): remembers the tablet on this phone, then opens its game page.
- `?c=12` (a printed clue card): opens the remembered tablet's game page with clue 12.

Only private network addresses are accepted. Source of truth: `forwarder/index.html` in the game repo.
