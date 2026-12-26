---
title: Character and Vehicle Tokens
description: Place actors from your game or library and keep their map tokens linked to live sheets
---

A linked token represents a character or vehicle from your RPG Sessions game. Its name, visibility, stats, sheet, and other actor details stay connected to the game table, so you don't need to update the map separately when something changes.

## Place an Actor from the Game

Open **Assets** and select **Your Content**. Under **At the table**, you'll find characters and vehicles already in the game, grouped into:

- Player Characters
- Player Vehicles
- NPCs
- NPC Vehicles

![The Your Content tab showing characters from the current game](../../../../assets/guides/maps/features/character-tokens/at-the-table.png)

Select an actor under **At the table** to place a linked token at the center of your current map view. The token uses the actor's image if it has one. Placing the token this way doesn't add another entry to the game table.

## Add an Actor to the Game

If the actor is in your library and hasn't joined the game yet, you can add it to the table and place its token from Maps.

1. Open **Assets** and select **Your Content**.
2. Next to **At the table**, choose **Add PC** for a player character or player vehicle. If you're the GM, choose **Add NPC** for a non-player character or NPC vehicle. You can only select actors from your own library.
3. In **Select from library**, select the actor and click **Add**. The actor joins the game table and Maps prompts you to place its token.
4. Click where you want the linked token to land.

If you've selected an actor and change your mind before clicking **Add**, click **Cancel** to leave the table as it was. If you've already clicked **Add**, pressing `Esc` while the map has focus cancels token placement. The actor stays at the table without a token. To place it later, reopen **Your Content** and select it once under **At the table** so you can use the entry you already added.

## Token Stats

Character tokens can show:

- Current wounds and wound threshold
- Current strain and strain threshold
- Character name
- Minion group count

Vehicle tokens can show:

- Current hull trauma and threshold
- Current system strain and threshold
- Vehicle name
- Crew portraits when crew assignments are available

![Two characters with strain and wound bars visible, one empty and one partially filled to show each state](../../../../assets/guides/maps/features/character-tokens/stats.png)

These values update when someone changes the linked sheet through Maps, the game table, or the Discord bot.

<div style="max-width: 900px; margin-inline: auto;">

![Linked character and vehicle tokens placed together on a map](../../../../assets/guides/maps/features/character-tokens/linked-tokens.jpg)

</div>

## Minion Groups

A single token can represent a group of minions. The label shows the remaining count in the form `3/5`, and the wound bar scales to the group's full capacity.

A minion is defeated when wounds exceed its individual wound threshold. For a five-minion group with a threshold of 5:

| Wounds | Minions Remaining |
|--------|-------------------|
| 0 to 5 | 5 |
| 6 to 10 | 4 |
| 11 to 15 | 3 |
| 16 to 20 | 2 |
| 21 to 25 | 1 |

![A minion group on the map](../../../../assets/guides/maps/features/character-tokens/minions.png)

If defeated-token greyscale is enabled in [Settings](/docs/maps/features/settings-and-performance), the token image also changes as the group is eliminated.

## Visibility Levels

The game table's actor visibility controls what players can learn from a linked token.

| Visibility | Token | Name | Stats and Sheet |
|------------|-------|------|-----------------|
| Hidden | Shown     | `?????` | Hidden |
| Visible | Shown | `?????` | Hidden |
| Known | Shown | Shown | Hidden |
| Full | Shown | Shown | Shown |

The GM always sees the real actor and can edit its visibility. A GM using [Player Preview](/docs/maps/features/gm-controls#preview-the-player-view) sees the player-facing result instead.

Map visibility still applies on top of actor visibility. A token can also be hidden by:

- The asset's hidden toggle
- A GM-only layer
- Fog of war
- Lighting concealment

## Movement Permissions

GMs can enable **Restrict Token Movement to Owners** in Settings. When it is on, players can move their own character tokens but can't move another player's token.

The setting doesn't limit the GM. Asset locking, layer locking, and wall collision can still prevent movement for other reasons.

## Open the Quick Sheet

Select a linked character or vehicle token to open its [quick sheet](/docs/maps/features/sheets). The selected-asset action bar also has a Sheet button, so you can reopen a sheet after closing it without selecting another token.

## Flip a Token

- `Shift` + `F` flips the current selection horizontally.
- `Shift` + `V` flips the current selection vertically.

With several assets selected, Maps mirrors the full group around its center and flips each image. This works well for formations and repeated map tiles.
