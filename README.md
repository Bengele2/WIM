# WIM (WoW Instant Messenger) for Hour of Twilight

WIM 3.3.5 shows whispers and chat in instant messenger windows. This version is adapted to the Hour of Twilight client.

Original addon by Pazza (Bronzebeard): https://www.wowace.com/projects/wim-3

## Install

Copy the `WIM` folder into `Interface/AddOns` in your Hour of Twilight folder. Type `/wim` in game for options.

## Changes from WIM 3.3.5

- Archetypes, with their colours and icons, replace the WotLK classes in message windows, names and the level filter.
- The talent spec shared with other WIM users is the archetype.
- Who lookups read archetypes and high levels correctly.
- A plain `/who` opens the Who list.
- Messages relayed from Discord show the Discord icon, also in history.
- WIM starts up once, even if `VARIABLES_LOADED` fires again.
- WIM loads on the native client, which has no `realmListbn` CVar.
- The minimap button waits for the minimap layout at login and sits above minimap art.

Edits in the code are marked `-- HoT:`.

## Licence

WIM is listed as All Rights Reserved on WowAce; rights to the original belong to its author. Embedded libraries keep their own licences.
