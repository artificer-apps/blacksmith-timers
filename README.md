# Blacksmith Timers

**[Download the newest version](https://github.com/artificer-apps/blacksmith-timers/releases/latest)**: the zip under Assets.

A small window that stays on top of the Roblox game Blacksmith and counts down what the game shows on screen:
the Reaper, meteors, the Present Drop, the Ancient Warriors, flowers, bosses and your smelter.

**Unofficial.** Made by a player. Not connected with, or approved by, Roblox or the makers of Blacksmith. Whether you may
use a helper like this is up to their rules: check them, and use it at your own risk.

## Start

1. You need Windows 10 or 11, and Roblox from roblox.com.
2. Unzip the whole folder somewhere you can write, such as Documents. Don't run it from inside the zip.
3. Double-click **Blacksmith Timers.exe**.
4. Windows may say "Windows protected your PC", because the app isn't signed. If you got it from someone you trust:
   **More info**, then **Run anyway**.
5. Play Roblox in a window or borderless. Keep the timers off the middle of the game.

If it says **Add English to Windows**: Settings > Time & language > Language & region > Add a language > English (United
States). Your Windows can stay in its own language.

When there is a newer version, an orange bar says so. Click it, and the app downloads the new version from its GitHub page,
checks it and restarts as that one, with your timers. It never updates without your click. Keep the app in a folder of its
own: with other files beside it, the bar only shows the download page.

To remove it, delete the folder, and `%LOCALAPPDATA%\BlacksmithTimers`, where it keeps your timers.

## Use

It fills itself in while you play:

- **The Reaper, meteors and the Present Drop** are the same on every server. The Reaper's and the meteor's times are built in.
- **Warriors**: a box in full color means one is up. Ask its hunter, and the app knows whether it's gone on your server.
- **Flowers**: ask their keeper once per server. The app counts on from there, and learns how often they bloom. A `?` means it is
  going by an older answer; **ask keeper** means that one is too old. "Bloomed" may have been picked by someone already.
- **The Head Snowman and other bosses** come in the list once you see their clock.
- **Smelter** and **Daily Gift**: open its window once, and again after you collect.

Every server has a name, such as "Iron Fox", made from its id. It is the same for everyone who uses this app, so you can tell
a friend where something is up.

| Button | It does |
|---|---|
| **Hop** | Joins a server with few players that you haven't been on lately |
| **Join** | Joins the server of the row you picked |
| **✕** on a row | Shows when you point at the row. Removes it; click the row within 5 seconds to undo |
| **Timers / Timetable** | The two views |
| **Check for updates** | Looks for a newer version right away. By itself the app looks at the start and every 6 hours |
| **Feedback** | For a problem, an idea or something new to track, see below |

Make the window small and it keeps the same parts, only lower. **Check for updates** and **Feedback** are then behind **•••**, and the
mouse wheel goes through the list.

When the Reaper's gates are open, or a meteor or warrior calls for another server, a wide hop button shows by itself.
Every hop is your own click.

## If it misses things

- It was made on a 2560 x 1440 screen. On 1920 x 1080 and 4K, enlarged and shrunken pictures of the game read almost as well.
  A small window (under about 1000 pixels high) misses more.
- An NPC's answer has to stay on screen for a second or two.
- It only looks while Roblox is the window in front, and the game has to be in English.
- After a game update a text may have changed.

## Feedback

Click **Feedback** when something is missed or wrong, best right away, or when you have an idea. For something new to track,
write what it's called, where it is and how you know when it's due; a screenshot helps. The app adds what it
read and did in the last half hour, its version and your screen's size. It leaves out words that may be a player's name and
shows them as [?]; look it over, change what you like, then copy it and send it. Nothing is sent by itself. If the app closes
unexpectedly, it offers this at the next start.

## What it does and doesn't do

- It reads the screen with Windows' own text recognition, on your PC. Pictures are never saved or sent.
- It reads Roblox's log file on your PC to know which server you are on.
- It asks Roblox's public web list which servers have room and, in some downloads, GitHub whether there is a newer version.
  Nothing else goes over the internet.
- It never touches the game's memory or traffic, and never clicks, types or plays for you.
- `%LOCALAPPDATA%\BlacksmithTimers\timers.log` holds lines of text it saw in the game. It leaves out lines that look like
  chat or name other players, but it can hold some: send feedback instead of this file.

## License

MIT. The license texts are in the download.
