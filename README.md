# Daily Duel

A pixel-art street fighting game that runs in the browser, with a new boss every day.

The main game is **Street mode**, a side-scrolling beat-'em-up in the style of Streets of Rage. There's also a turn-based daily boss puzzle, an arcade ladder and online matches.

![Title screen](screenshots/1-title-menu.png)

## Street mode

Fight left to right through 7 stages, each ending in a boss: the neon strip, a back alley, a sunset pier, the rooftops, a subway station, a boxing gym and a rainy midnight street. Beat a stage to unlock the next.

- **Combos:** tap hit for jab, jab, uppercut, roundhouse. The combo only keeps going while your hits land.
- **Jump kicks:** jump, then hit, for a flying kick that knocks enemies down.
- **Special:** a spinning attack that hits everyone around you. It costs some health, which you earn back by landing hits before you get hit.
- **Grabs and throws:** walk into an enemy to grab them. Hit to knee them, or jump (or hold away and hit) to throw them into other enemies.
- **Juggles:** knocked-down enemies can be hit again while they're in the air.
- **Pickups:** smash trash cans, barrels and crates for apples, chicken, coin bags and weapons (pipe, bat, knife, nunchaku, katana). Weapons break after a number of hits.
- **Enemies:** street thugs, slow heavy brutes, and slashers who dash in with knives.
- **Bosses:** each boss has a big signature move and shows its tell right before it. If you hit a boss too many times in a row, it gets angry and fights through your hits for a moment.
- **Gear:** your locker weapon starts in your hands, armour adds health, and upgrades give extra health, speed and a life.

| | |
| --- | --- |
| ![Stage select](screenshots/8-street-stage-select.png) | ![Combo](screenshots/9-street-combo.png) |
| ![Boss](screenshots/10-street-boss.png) | ![Controls](screenshots/11-street-controls.png) |

## Other modes

- **Daily:** everyone faces the same boss with the same habits. Three tries, then share your result grid. Gear is looks only here, so it stays fair.
- **Arcade:** random bosses back to back. They get tougher as your win streak grows.
- **Online:** quick match against anyone searching, or create a room and send a friend the 4-letter code. Moves stay hidden until both players have picked.
- **Shop:** spend coins on Street, Neon and Legend crates, or on upgrades.
- **Locker:** equip weapons, armour and outfits.

Coins are earned by playing. There is no real money.

## Controls

**Street mode**

| Key | Action |
| --- | --- |
| Arrows or `WASD` | Move (8 directions) |
| `J` or `Z` | Hit |
| `K`, `X` or `Space` | Jump |
| `L` or `C` | Special |
| `Esc` or `P` | Pause |

On phones, Street mode shows a joystick and Hit, Jump and Special buttons under the game.

<img src="screenshots/12-street-phone.png" alt="Street mode on a phone" width="300">

**Daily duel and arcade**

| Key | Action |
| --- | --- |
| `1` or `J` | Punch |
| `2` or `K` | Kick |
| `3` or `L` | Block |
| `Enter` | Start / confirm |
| `Esc` | Back |
| `M` | Sound on/off |

## Running it

It's a single file. Open `index.html` in a browser to play solo (Street, Daily, Arcade, Shop, Locker).

Online play and saving progress to an account use features of the claude.ai artifact page it was built for. Opened anywhere else, the game works solo and saves progress in the browser.

## Screenshots

| | |
| --- | --- |
| ![Shop](screenshots/2-shop-crates.png) | ![Crate opening](screenshots/3-crate-opening.png) |
| ![Locker](screenshots/4-locker-gear.png) | ![Room code](screenshots/5-online-room-code.png) |
| ![Online VS](screenshots/6-online-vs.png) | ![Online fight](screenshots/7-online-fight.png) |

All characters, places and signs are original.
