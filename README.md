# EmergencyAnnounce

A small WoW: Forever addon that announces two kinds of cooldown the moment your cast succeeds:

- **Protective cooldowns on others:** it whispers the person and tells your party or raid. Blessing of Protection, Blessing of Freedom, Divine Intervention, Innervate, Rebirth, Fear Ward, Soulstone.
- **Your own defensive cooldowns:** it tells your party or raid. Last Stand, Shield Wall, Frenzied Regeneration, and more you can switch on.

## Install

Get it on [CurseForge](https://www.curseforge.com/wow/addons/emergencyannounce) with the CurseForge app, or install it by hand:

1. Download `EmergencyAnnounce-<version>.zip` from the [Releases page](https://github.com/illepic/EmergencyAnnounce/releases/latest).
2. Extract it into `World of Warcraft\_forever_\Interface\AddOns`, so that you end up with `AddOns\EmergencyAnnounce\EmergencyAnnounce.toc`.
3. Restart the game, then type `/ea` to open the options.

## Protective cooldowns on others

Whispered to the person and announced to your group.

| Class | Spell | Option | Starts |
| --- | --- | --- | --- |
| Paladin | Blessing of Protection | `bop` | On |
| Paladin | Blessing of Freedom | `freedom` | On |
| Paladin | Divine Intervention | `di` | On |
| Paladin | Lay on Hands | `loh` | Off |
| Paladin | Blessing of Sacrifice | `sacrifice` | Off |
| Druid | Innervate | `innervate` | On |
| Druid | Rebirth | `rebirth` | On |
| Priest | Fear Ward | `fearward` | On |
| Priest | Power Infusion | `pi` | Off |
| Warlock | Soulstone | `soulstone` | On |

## Your own defensive cooldowns

Announced to your group. Not in a group, nothing is sent, since there's no group to tell.

| Class | Spell | Option | Starts |
| --- | --- | --- | --- |
| Warrior | Last Stand | `laststand` | On |
| Warrior | Shield Wall | `shieldwall` | On |
| Warrior | Retaliation | `retaliation` | Off |
| Druid | Frenzied Regeneration | `frenziedregen` | On |
| Druid | Barkskin | `barkskin` | Off |
| Paladin | Divine Shield | `divineshield` | Off |
| Paladin | Divine Protection | `divineprotection` | Off |
| Paladin | Templar's Bulwark | `bulwark` | Off |
| Mage | Ice Block | `iceblock` | Off |
| Rogue | Evasion | `evasion` | Off |
| Hunter | Deterrence | `deterrence` | Off |

You only see your own class's spells. Every rank of each spell counts.

## Features

- **Only successful casts are announced**, for both kinds. Pressing the key repeatedly, being out of range or on cooldown, or being interrupted sends nothing.
- **Whispers go to real players only**, never to you and never to NPCs. Only protective cooldowns on others are whispered.
- **Group messages go to the chat for the group you're in**: party, raid or instance chat. You can pick another output in the options. Not in a group, a protective cooldown on someone is only whispered to them, and your own defensive cooldowns aren't announced.
- **Separate wording** for protective cooldowns on others and for your own defensive cooldowns.
- **Works in any client language.** Spells are matched by the game's own spell names.
- **Options page and profiles.** Esc > Options > AddOns > EmergencyAnnounce. Spell icons, the game's own spell descriptions on hover, and live previews of your messages in chat colours. Share one setup across characters or keep one per character.

## How a cast is confirmed

EmergencyAnnounce announces a spell once the game confirms your cast succeeded:

1. When you press the spell, the game reports the cast and who it's aimed at. EmergencyAnnounce notes it but sends nothing yet.
2. When the game confirms that same cast succeeded, EmergencyAnnounce announces it. The confirmation is matched to the cast by the game's own ID for that one cast.

If the cast fails (out of range, on cooldown, out of mana, interrupted), no confirmation comes and nothing is sent.

What it doesn't check is what happens on the target afterwards. A successful cast means the spell went off, not that its effect stayed: a Rebirth still has to be accepted, and a blessing can be removed straight away. EmergencyAnnounce doesn't watch the target's buffs or read the combat log.

## Where the group message goes

By default, group messages go to the **Group** channel, which uses the chat for the group you're in:

| You're in | Group message goes to |
| --- | --- |
| A party | Party chat |
| A raid | Raid chat |
| A group the game made for you (dungeon finder, battleground) | Instance chat |
| Not in a group | No group message. A protective cooldown on someone, such as a stranger you save while questing, is only whispered to them. Your own defensive cooldowns aren't announced, since there's no group to tell. |

To send group messages somewhere else, use the **Output** section of the options (provided by [LibSink](https://www.curseforge.com/wow/addons/libsink-2-0)). You can pick a single channel such as party, raid or instance, or show the message only on your own screen: your chat window, the game's error text or floating combat text. Pick **None** to send no group message; whispers are still sent.

The whisper doesn't depend on the output: it always goes to the person you cast on, and in a raid it reaches anyone in the raid, not just your own subgroup.

## Commands

| Command | What it does |
| --- | --- |
| `/ea` | Open the options page |
| `/ea help` | List every option you can change from chat |
| `/ea whisper [on\|off]` | Whisper the person you cast your protective cooldown on |
| `/ea output` | List the outputs you can send group messages to |
| `/ea <spell option> [on\|off]` | Turn a spell on or off, for example `/ea innervate on` or `/ea laststand off` |
| `/ea whispertext <text>` | Whisper wording for protective cooldowns on others. `{spell}` and `{target}` are filled in |
| `/ea grouptext <text>` | Group wording for protective cooldowns on others |
| `/ea selftext <text>` | Group wording for your own defensive cooldowns |
| `/ea test` | Preview the messages in your own chat |

Default wording:

| Message | Default |
| --- | --- |
| Protective cooldown on others, whisper | `{spell} on you!` |
| Protective cooldown on others, group | `{spell} on {target}` |
| Your own defensive cooldown, group | `Used {spell}!` |

`{spell}` becomes a link showing the spell's name, with no rank. Hover or click it in chat to see the game's own tooltip for the exact rank you cast. Each message must contain `{spell}` and can be up to 150 characters, which leaves room for the link and the name within the game's chat limit.

## Limits

- WoW: Forever only (interface 16001).
- **Blocked chat.** The game sometimes blocks chat messages from addons. When that happens, EmergencyAnnounce shows the message in your own chat window instead.
- **Raid warning.** LibSink's channel list includes raid warning, but only the raid leader and assistants can send one. From anyone else the message isn't delivered.

## My other addons

All on CurseForge:

- [WipeInsurance](https://www.curseforge.com/wow/addons/wipeinsurance): for paladins, shows who to Divine Intervention before a wipe so they can rez everyone.
- [CantHealAnnounce](https://www.curseforge.com/wow/addons/canthealannounce): for healers, tells your group when you can't heal and when you can again.

## Building and releasing

Check the code with [luacheck](https://github.com/lunarmodules/luacheck) (settings in `.luacheckrc`; the bundled libraries are skipped):

```powershell
luacheck .
```

To release a new version:

1. Add a `## X.Y.Z` section at the top of `CHANGELOG.md` and set `## Version: X.Y.Z` in `EmergencyAnnounce.toc`.
2. Commit and push.
3. Tag and push the tag:

   ```powershell
   git tag -a vX.Y.Z -m "EmergencyAnnounce X.Y.Z"
   git push origin vX.Y.Z
   ```

The [Release workflow](.github/workflows/release.yml) then runs the [BigWigs packager](https://github.com/BigWigsMods/packager) (settings in `.pkgmeta`): it builds the zip, publishes the GitHub release with the changelog, and uploads the same zip and changelog to CurseForge for WoW Forever. Tags with `beta` or `alpha` in them are published as beta or alpha.

## Credits

- Built on [Ace3](https://github.com/WoWUIDev/Ace3) (AceAddon, AceConsole, AceDB, AceDBOptions, AceLocale, AceGUI, AceConfig), included in `Libs` under its own licence (`Libs/Ace3-LICENSE.txt`).
- Where group messages go is handled by [LibSink-2.0](https://www.curseforge.com/wow/addons/libsink-2-0) by Funkeh and Rabbit, included in `Libs`.
- Spell availability on WoW: Forever checked against [talentsforever.com](https://talentsforever.com) data, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Licence

Copyright (C) 2026 Garreth Stonecrash. GPL-3.0-or-later. See [LICENSE](LICENSE).
