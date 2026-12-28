# Multi Roblox

A free Windows app for running several Roblox accounts at the same time.

- Launch, close, restart and arrange many accounts with one click
- Keep games open with anti-AFK and automatic rejoin
- Groups, profiles, schedules and hotkeys
- Live pictures of every game, CPU and memory graphs, play history
- CPU saver, FPS and graphics presets
- Your own colors, background picture, side bar and hotkeys
- English, Spanish and Brazilian Portuguese

![The accounts screen, with made-up accounts](pictures/accounts.png)

## Download

1. Open [the latest release](../../releases/latest) and download `MultiRoblox.zip`.
2. Unzip it and open `MultiRoblox.exe` in the `MultiRoblox` folder.
3. Press **Add accounts**, then **Sign in with Roblox**, and sign in to your own account. Do this once for each account.

You need 64-bit Windows 10 or 11. Windows may warn that the publisher is unknown, because the app isn't signed.

New versions are offered inside the app. Press **Install** and it updates itself. Have an idea? [Send it here](../../issues/new?template=idea.yml). See [what changed in each version](CHANGES.md) and the [known problems](KNOWN-PROBLEMS.md).

## Your accounts stay on your PC

The app comes without any accounts. You sign in on Roblox's own page, and the app never saves your password. It keeps the login cookie that Roblox gives back. That cookie works like a password: **never send it to anyone**. Cookies are encrypted for your Windows user, saved in `%APPDATA%\MultiRoblox`, and only sent to Roblox. Backups never contain them.

The app also asks GitHub for new versions and ipinfo.io where a game server is. You can turn both off in Settings. Discord alerts are only sent if you add your own webhook. Help, **Connections** in the app lists every website it uses and why.

## Pictures

The accounts and games in these pictures are made up.

![Live pictures of every open game](pictures/live-view.png)

![Open games with their memory and CPU use](pictures/open-games.png)

![Play history per account](pictures/history.png)

## Before you use it

This is not made or approved by Roblox. Running several games, anti-AFK and changing Roblox's one-game limit can go against the rules of Roblox or of a game. Use it at your own risk.

## Common questions

**Can I get banned for using this?**
It is possible. Roblox didn't make or approve this app, and running several games or anti-AFK can go against the rules of Roblox or of a game. Use it at your own risk, and try it with accounts you can afford to lose.

**Why does Windows warn me about this app?**
Because it isn't signed with a paid certificate, so Windows doesn't know who made it. Only download it from its GitHub page.

**Are my accounts safe?**
They stay on this PC. Cookies are encrypted for your Windows user and only sent to Roblox. Never send anyone a cookie: it works like a password.

**An account says Login expired. What now?**
Roblox ended that login, for example after a password change. Press Sign in again next to the account. Its settings stay.

**Only one game opens. Why?**
Close every Roblox window, then launch from this app. If it keeps happening, open More, Check for problems.

**Games still disconnect after 20 minutes. Why?**
Check that Anti-AFK is on at the top. It has to bring each game to the front for a moment, which doesn't work while the PC is locked or asleep.

**A hotkey does nothing. Why?**
Another program may use the same keys. Settings, App and hotkeys marks those in orange. Click the keys there to choose others.

**My PC gets slow. What helps?**
Turn on CPU saver at the top, or use Suggest settings for my PC in Settings, FPS and graphics. More, What is slowing my PC shows how many games fit.

**An update broke something. What now?**
Settings, App and hotkeys has a button to go back one version. Your settings are backed up before each update.

Found a problem? [Report it here](../../issues). Leave out account names, and never post a cookie.

## License

Free to use. All rights reserved: please don't republish, sell or change and share it.
