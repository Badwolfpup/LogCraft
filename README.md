<img src="icon.png" alt="" width="96">

# LogCraft

A Windows app for World of Warcraft raiders. It reads the combat log on your own computer and shows what killed you and what you could have used, and it sims your gear, drops and talents with [SimulationCraft](https://www.simulationcraft.org/).

## Install

1. Download [LogCraft-win-Setup.exe](https://github.com/Badwolfpup/LogCraft/releases/latest/download/LogCraft-win-Setup.exe) and run it.
2. Windows may say that it protected your PC, because the app isn't signed. Only go on if you downloaded it from this page: choose **More info**, then **Run anyway**.
3. Start LogCraft from the Start menu.

You can also use [LogCraft-win-Portable.zip](https://github.com/Badwolfpup/LogCraft/releases/latest/download/LogCraft-win-Portable.zip), which needs no installing. Unpack it anywhere and start `LogCraft.exe`.

When there is a newer version, the app downloads it and shows **Update ready, restart** at the top.

## Good to know

- Logs, settings and sims are kept on your computer, in `%LOCALAPPDATA%\SimcAnalyzer`. They stay there if you remove the app.
- For the log part, turn on **Advanced Combat Logging** in the game's settings and write `/combatlog` when the raid starts.
- Sims need SimulationCraft, which the app downloads with the [GitHub CLI](https://cli.github.com/). Install it and run `gh auth login` once. The log part works without it.

LogCraft is a hobby project. It isn't made or endorsed by Blizzard Entertainment, SimulationCraft or Warcraft Logs.
