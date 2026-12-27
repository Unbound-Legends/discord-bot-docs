---
title: Encounters
description: Activate saved encounters and place their characters and vehicles on a map
---

The Encounters tab connects Maps to encounters built in RPG Sessions. A GM can add encounter actors to the game table, place their tokens, and return to the same encounter later without uploading separate token images.

## Open Encounters

1. Open **Assets**.
2. Select the **Encounters** tab.
3. Search by encounter name if needed.

The list separates encounters already connected to the current page from other encounters in the game.

## Read Encounter Status

An encounter card can show:

- **Activate** when its actors still need to be added to the table
- **Add missing** when part of the encounter is already active
- **At table** when the required actors are already present
- **No actors** when the encounter doesn't contain placeable characters or vehicles
- A placed count showing how much of the encounter is already on the page

![The mobile Encounters tab showing encounters on the current page and encounters available to activate](../../../../assets/guides/maps/features/encounters/encounters-view.png)

## Activate an Encounter

1. Select **Activate** or **Add missing**.
2. Review the RPG Sessions confirmation if it appears, then wait for **At table**.

Maps keeps the encounter locked until both character and vehicle updates finish, so a second click won't create duplicates.

## Place Encounter Tokens

Open an encounter to see its actors, then choose one of these placement options:

- Select one or more actors, then select **Add Selected**.
- Select **Add All to Map** to place every actor in the encounter.

Maps waits for the token images to load, sizes them consistently, and places the group around the center of your current view.

Tokens created before the actor reaches the table use staged data, including the encounter name and portrait. After activation finishes, the token switches to the live character or vehicle sheet.

| Before activation | After activation |
| --- | --- |
| ![A staged encounter token before its actor is added to the table](../../../../assets/guides/maps/features/encounters/staged-token.jpg) | ![The same encounter token linked to its live actor after activation](../../../../assets/guides/maps/features/encounters/live-token.jpg) |

## Resolve an Ambiguous Staged Token

Older staged tokens may not include a unique encounter source. If more than one encounter could match, Maps asks you to choose the correct one before activation.

After you choose and activate the encounter, the token links to the live actor when the roster refresh completes.

## Visibility and Player Access

Only GMs can browse and activate encounters from Maps. See [actor visibility levels](/docs/maps/features/character-tokens#visibility-levels) for what players can see once the actors are at the table.

A placed token can give away an adversary's position even at **Hidden**. Use **Add as hidden** or [choose a GM-only layer](/docs/maps/features/character-tokens#conceal-a-tokens-position) before placing encounter tokens.

## Encounter Prep Workflow

Build the encounter in RPG Sessions and open its destination map page before you start.

1. In **Assets > Encounters**, enable **Add as hidden**, then activate the encounter.
2. Once the encounter shows **At table**, close **Assets** and open **Actors**. Select **Open** beside each NPC or NPC vehicle you want to keep off the player roster, then set **Player Visibility** to **Hidden**.
3. Return to **Assets > Encounters** and select **View** for the encounter. Choose **Add All to Map**, or select the actors you want and use **Add Selected**.
4. Move the hidden tokens into position. Switch to **Player View** and check that the tokens are absent from the map and **Map Assets** before returning to **GM View**.
