# Les duels de Claudius (buzzergame-claudius)

Home-made TV game platform for **two players, Nic vs Isa**, each with a phone as a buzzer/console,
the TV (the Mac, AirPlay) as the screen, Claudius (Claude's character, synthesized voice) as the host.
Fourth project of the family, after « Le grand jeu d'Isabelle » (`laquestion`, Dec 9 2026), « La
question à Claudius » (`laquestion-claudius`) and « L'image à Claudius » (`limage-claudius`, whose
engine this platform starts from). Original games: never reuse a TV show's name, logo, music or look.

**Status (Dec 12, 2026): designed, nothing built yet.** Start with step 1 below.

## Working with Nicolas

- He writes in French; UI texts and game content are French (Québec). **Code, identifiers and comments
  are English.** Keep tech jargon in English (« sandbox »). His Mac UI is in English.
- Commit messages: French, conventional prefix. Push only when asked.
- Personal project: $0 (no paid API: local answer judge).
- Nic and Isa love points and a clear winner who can tease the other: bragging rights matter.
  Claudius teases kindly (the couple went through a hard time after moving to Saguenay in 2025).
- Jack and Gaïa are their **dogs**: they don't play (they sleep and eat « nonosses »). Fine for jokes.

## Design agreed with Nicolas (Dec 12)

**One app, many games.** The platform (relay, phones, two players, fair buzzer with tap-time
arbitration, lenient judge, Claudius's voice, scores) + one **module per game**. On a phone before
playing: pick the format and the game(s).

Match formats:
- **Partie rapide**: one game, X rounds.
- **Aléatoire**: X rounds, a wheel spins on the TV to pick each round's game.
- **Marathon**: every game once.
- **L'émission**: 3-4 rounds of different games + a **final with bets** (each stakes part of their
  points; « le chiffre juste » fits).
- **Championnat**: a season over several evenings, standings kept between sessions.
Bragging: permanent record (« Saison des Fêtes : Isa mène 7 à 4 »), current champion crowned on the
welcome screen, streaks, Claudius's teasing, winner's lap of honour.

Games (Nicolas's picks):
- **L'image à Claudius** — move it in with its secret bank of 65 images (`limage-claudius/jeu/images/`).
  Nicolas insisted: don't forget it.
- **Le chiffre juste** — a number question (countries in the world, stars in the Milky Way, Eiffel
  Tower steps, Portugal's population, Everest's height…); each types a number, closest wins.
- **Le duel de réflexes** — tap as soon as X appears… but Y and Z appear too (any symbols); a wrong
  tap costs a point.
- **Qui suis-je?** — clues read one by one, 5 points at the first clue down to 1.
- **Les émojis** — to try: a title/expression in emojis appearing one at a time.
- Liked, for later: **L'intrus**, **Dans l'ordre!**, **Dessine-moi ça** (one draws on the phone, the
  drawing shows live on the TV, the other buzzes).

Plan: 1) platform + Partie rapide + Aléatoire + record; L'image à Claudius, le chiffre juste, le
duel de réflexes. 2) Qui suis-je?, les émojis, L'émission. 3) L'intrus, Dans l'ordre!, Dessine-moi
ça, Championnat.

## Secrets

Nicolas plays: every content bank (images, numbers, clues, emojis…) is **secret from him**. Built only
by subagents that encode in the same command (base64 JSON, files with random names), checked by
scripts that print ids and counts only. Never print, quote, screenshot or describe bank content.
Tests use small clear test sets.
