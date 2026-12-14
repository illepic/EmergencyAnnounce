# Changelog

## 1.4.1

- Fixed: a profile you picked could be forgotten at the next login, putting you back on Default. It happened when another addon, such as Questie, came with a newer Ace3 than this one. This addon now comes with the latest Ace3 code, which saves your choice under your character's full name (first name and surname).
- **After updating, check your profile.** If you picked one other than Default, you may need to pick it once more. The profiles themselves are kept.
- A cast's confirmation is matched by the game's own ID for that one cast, so the extra 5 second limit is gone. Nothing changes in game.
- The Profiles page is the standard Ace3 one again: its "Current Profile" line is no longer widened.

## 1.4.0

- Where the group message goes is now picked in a new **Output** section of the options (provided by LibSink). It starts on the Group channel: party chat in a party, raid chat in a raid, instance chat in groups the game made for you. You can pick another channel or show the message only on your own screen.
- Removed the **Tell my group** switch and the **In a raid** choice (raid warning, my subgroup only, don't announce). In a raid, group messages now go to raid chat. If you had group messages turned off, pick **None** under Output.
- When the game blocks chat, the line in your own chat now shows the message that wasn't sent.

## 1.3.5

- Fixed: a protective cooldown cast on yourself could whisper you and name you in the group message, instead of saying "myself". The addon now recognizes you by your character, not by how your name is written, so a surname no longer gets in the way.

## 1.3.4

- Each spell's name is looked up once at login and reused for chat links, the options page and the previews.

## 1.3.3

- Fixed: spells with several ranks, such as Blessing of Protection, came out garbled in chat. The spell link now shows just the spell's name, with no rank; its tooltip still shows the rank you cast.

## 1.3.2

- Only ever sees your own casts: the game now passes EmergencyAnnounce your casts alone, instead of every cast around you.
- Lighter: looks up only your own class's spells, remembers each spell it has checked, and reads your name once at login.
- No longer needs the AceEvent library.

## 1.3.1

- Clearer wording: spells are announced when your cast succeeds. The README explains how a cast is confirmed and what isn't checked.
- If chat is blocked when you use one of your own defensive cooldowns, the note in your chat names just the spell.
- The spell in each message is a chat link to the exact rank you cast. Hover or click it to see the spell's tooltip.
- Message text can be up to 150 characters, so the filled-in message, link included, stays within the game's chat limit. Longer text is refused with a note instead of failing to send.
- Smaller code: uses WoW: Forever's own spell, chat and addon functions directly.

## 1.3.0

- Choose where the group message goes in a raid: raid chat (default), raid warning, your own subgroup only, or nothing. Options > Announce > In a raid, or `/ea raid <raid|warning|subgroup|off>`. Raid warning needs raid leader or assistant; otherwise the message goes to raid chat.
- Spells are matched by the game's own spell name, so every rank counts, including ranks WoW: Forever adds.
- Removed the repeat delay setting (and `/ea throttle`). Each successful cast is announced once, and these spells' cooldowns already keep announcements apart.

## 1.2.2

- Bump for publishing.

## 1.2.1

A livelier options page:

- Each spell checkbox shows the spell's icon, and hovering it shows the game's own description of the spell.
- A short introduction with the addon's icon and version at the top.
- Live previews under each message box, in chat colours, showing exactly how the whisper and group messages will look as you type.
- A clearer explanation of `{spell}` and `{target}`, at the top of the Messages section.
- The options page and README explain where group messages go: party chat in a party, raid chat in a raid, instance chat in dungeon finder and battleground groups.
- The Profiles page shows the current profile's name on one line.

## 1.2.0

EmergencyAnnounce now announces two kinds of cooldown: protective cooldowns you cast on others, and your own defensive cooldowns.

- More protective cooldowns on others: druid Innervate and Rebirth, priest Fear Ward (and Power Infusion, off by default), warlock Soulstone.
- New: your own defensive cooldowns are announced to your group: warrior Last Stand and Shield Wall, druid Frenzied Regeneration. Barkskin, Retaliation, Divine Shield, Divine Protection, Templar's Bulwark, Ice Block, Evasion and Deterrence can be switched on. They have their own wording (`Used {spell}!`).
- A real options page: Esc > Options > AddOns > EmergencyAnnounce. `/ea` opens it.
- Profiles: share one setup across characters, or keep one per character.
- Every option can still be changed from chat. `/ea help` lists them, for example `/ea innervate on`. Spells are now turned on and off by name alone: `/ea loh on` replaces `/ea spell loh on`.
- Built on the Ace3 libraries.
- An icon in the addon list (the game's own Battle Shout icon).
- Settings from 1.1.0 are reset to the defaults once.

## 1.1.0

- Spells are matched by spell ID, so the addon works in every client language.
- Settings are saved and changed in game with `/ea`. Type `/ea help` for the list.
- Divine Intervention is announced too.
- Lay on Hands is now off by default: it's a big heal, but it doesn't change what the target should do. Turn it back on with `/ea spell loh on`.
- Optional Blessing of Sacrifice announcements (off by default).
- Message text uses `{spell}` and `{target}`.
- Whispers to players from other realms use their full name.

## 1.0

- First version: Blessing of Protection, Blessing of Freedom and Lay on Hands.
