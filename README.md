<img src="icon.png" alt="" width="96">

# LogCraft

A Windows app for World of Warcraft raiders. It reads the combat log on your own computer and shows what killed you and what you could have used, and it sims your gear, drops and talents with [SimulationCraft](https://www.simulationcraft.org/).

## What it does

- **After a pull:** the first deaths side by side, what each player had left to use, and a replay of each, in your own video or as positions on the map.
- **Your DPS:** when you stopped casting, what the boss did then, and your cooldowns beside those in other players' logs. For now there are such numbers for Ula'tek on Mythic.
- **Your deaths and the raid:** what killed you through the night, and every player in every pull.
- **Interrupts:** who stopped which cast, and which ones got through.
- **Sharing:** share a raid night with your guild, live or afterwards, so that everyone can look at it in the app. Videos of the pulls too. Your rank in the guild decides what you may do, and the officers choose it.
- **Sims:** compare talent builds in different fights, the gear in your bags and the items in your Great Vault, find the drops and bosses that give you the most, and try gems, enchants and combinations of talents.

## Install

1. Download [LogCraft-win-Setup.exe](https://github.com/Badwolfpup/LogCraft/releases/latest/download/LogCraft-win-Setup.exe) and run it.
2. Windows may say that it protected your PC, because the app isn't signed. Only go on if you downloaded it from this page: choose **More info**, then **Run anyway**.
3. Start LogCraft from the Start menu.

You can also use [LogCraft-win-Portable.zip](https://github.com/Badwolfpup/LogCraft/releases/latest/download/LogCraft-win-Portable.zip), which needs no installing. Unpack it anywhere and start `LogCraft.exe`.

When there is a newer version, the app downloads it and shows **Update ready, restart** at the bottom of the menu.

## If something goes wrong

- The question mark at the top right of the app says what the page you are on shows. **Something isn't working?** in it, and **How to fix it** beside an error, show what to do step by step.
- **"Access is denied", or SimC, item data or pictures that don't get here:** an antivirus most likely stops the new files. Press **Try again** first. If that doesn't help, open Windows Security, **Virus & threat protection**, **Manage settings**, **Add or remove exclusions**, **Add an exclusion**, **Folder**, and add both of these folders, one at a time. Paste each one in the box beside Folder:
  - `%LOCALAPPDATA%\SimcAnalyzer`
  - `%LOCALAPPDATA%\LogCraft`

  Windows no longer checks what is in them, so only do it if you downloaded LogCraft from this page.

## Good to know

- Logs, settings and sims are kept on your computer, in `%LOCALAPPDATA%\SimcAnalyzer`. They stay there if you remove the app.
- Nothing is shared unless you turn it on for a night or a live log. What is shared then is that night's pulls, with the names, gear and talents of the raid. You choose whether anyone can read it or only the guild. Uploading needs a login with Battle.net and a character in the guild. The oldest ones are deleted when the space runs out.
- Videos are only uploaded if you choose it, and only members of the guild whose rank may watch videos can see them. The sound comes along as it was recorded, also your microphone if you record it.
- Reading public logs, your own logs and sims need no login. What is kept about you when you log in is told in the app, where you can also delete it: press your name at the top of the menu.
- For the log part, turn on **Advanced Combat Logging** in the game's settings and write `/combatlog` when the raid starts.
- The app downloads the newest [SimulationCraft](https://github.com/Badwolfpup/simc-nightly) by itself, about 16 MB, and looks for a newer one each time it starts.

LogCraft is a hobby project. It isn't made or endorsed by Blizzard Entertainment or SimulationCraft.
