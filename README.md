# Bastion Bell

Bastion Bell is a 3D voxel castle-defense game. One to four players hold a courtyard, a gate, and a bell against waves of monsters. Shoot the bell to call the next wave early. Guns, grenades, mines, and castle upgrades are bought with coins picked up in the field.

Live game: https://unclebill-spec.github.io/bastion-bell/

## Start flow

1. The burning-bush splash plays first. Click or press any key to continue.
2. The mode screen shows the castle from a high view. **Open Mode** is the playable choice. **Story Mode** is marked coming soon and cannot be selected.
3. Character select lists all six defenders. Player 1 sets the count to 1, 2, 3, or 4. Each active player picks a character. Two players may pick the same character; later copies wear a different shirt color. **Continue** goes to the main menu.
4. The main menu holds the map seed, the theme, and the other run options. **Defend the Castle** starts the run. Pause returns to this menu as **Resume Defense**.

Choosing a new level or game type returns to character select and starts fresh.

## Players

Play is local split-screen for 1, 2, 3, or 4 players. One player uses the full screen. Two players split top and bottom. Three players use two panes on top and a wide pane below. Four players use a 2×2 grid. Each player aims and shoots on their own view. Keyboard, mouse, and controllers (Xbox, 8BitDo Ultimate, 8BitDo Micro) all work.

## Controls

- Move: W A S D. Dash: Shift. Jump: Space.
- Shoot: left mouse button. Throw a grenade: right mouse button.
- Previous throwable: `[`. Next throwable: `G` or `]`.
- Controller throwable: D-pad left and right (Xbox / Ultimate).
- Drop a mine: `V` or right stick click. Equip a mine: `M` or Back.
- Split keyboard throwables: P2 Num4/Num6, P3 H/J, P4 K/L.
- Micro D-pad turns. L2+Select is the next throwable. L2+Start is the previous throwable.
- Reload: `1` or `R`. Aim down sights: `2`. Deploy or mount the dual .50 cal: `0`.
- Cycle weapons: middle mouse or scroll. Pause: `P` or Escape. Keyboard `P` shows **PAUSED / RESUME**.

## Defenders

Every defender has blue eyes. The bonus applies only to the player who picked that character, in every mode and in split-screen.

| Defender | Bonus | Look |
| --- | --- | --- |
| Lachlan | +25% max health | Cowboy hat, red shirt, jeans, brown cowboy boots |
| Ryan | +15% move speed | Cowboy hat, green shirt, jeans, brown cowboy boots |
| Finnegan | +20% ammo | Curly blond hair, red-and-blue jogging suit, light-up shoes |
| Killian | None (balanced) | Cowboy hat, blue shirt, jeans, brown cowboy boots |
| Heather | +10% damage | Curly blond hair, royal blue scrubs, red and white high-tops |
| Will | +2 grenades | Bald, grey and brown beard, navy scrubs, red and white sneakers with three white stripes |

## Finnegan Mode

Options includes an on/off row named **Finnegan Mode**. The default is ON, and the choice is saved between sessions. It affects only players who picked Finnegan.

When it is ON, Finnegan's guns do not run out of ammo, and a few seconds after he is killed he stands back up where he fell with full health and a short spawn protection. That can happen any number of times. His death does not end the level, the wave, or the score, even if he is the only player alive.

When it is OFF, Finnegan dies and uses ammo like everyone else. He still keeps the +20% ammo bonus.
