# FFXI Offline add-ons

Add-ons for **XI: Forever Offline** in one pack: Battle Pilot (auto-combat and the Battle Pilot Desk app), GearSync+, Curio Merchant, Augment Artisan+, VanaBar, PartyFrame, MapFrame, Puppet Heal, Blue Mage Plus, CatsEye Damage and a ReShade look. Each one works on its own: install only the ones you want.

## Install (first time, and after every XI Forever Offline update)
1. Download `GearSync_FriendPack_vX.Y.zip` from the newest [release](../../releases/latest) (the `.sha256` file next to it lets you check the download).
2. Unzip it into your XI Forever Offline folder (the one with `XI Forever Offline.exe`).
3. Open the launcher but do **not** press PLAY. Close FFXI and **stop the world server**.
4. Double-click `GearSync_FriendPack\INSTALL_ALL.bat`. It checks everything (read-only), starts after 5 seconds and installs what is missing, one project after another, with nothing to type. Every installer makes a backup first and checks its own work.
5. When it says so, close the launcher completely (also from the tray). It waits and carries on by itself.
6. Open the launcher, start the world server and press **PLAY** once.
7. Run `INSTALL_ALL.bat` again: every line should say `OK`.

In game: `/gsgear`, `/curio`, `/augment`, `/pilot`, `/vb`, `/pf`, `/mf`.

Or let Claude Code do it: open the pack folder in Claude Code and say "install this pack" (it follows `GearSync_FriendPack\CLAUDE_INSTALL.md`).

## Choose which add-ons you want
You can leave any add-on out, for example if you don't use VanaBar:
- in the **Battle Pilot Desk** (Updates page: one on/off switch per project), or
- from the pack folder: `GearSync\gsrun.bat after_update.py choices` lists the ids, and `GearSync\gsrun.bat after_update.py choose <id> off` (or `on`) switches one.

CatsEye Damage (damage formulas like CatsEyeXI) starts switched off; turn it on there if you want it. A switched-off add-on is not installed or repaired; the others keep working without it. Your choices stay when you unzip a newer pack over the old one.

## The Battle Pilot Desk: your hub
The Battle Pilot Desk is the main place to manage everything: it checks for updates, and from Battle Pilot v0.7.8 it also checks, installs, repairs and removes each project, asking before every step. If it can't find your game folder, use **Find it** or **Browse**.

## Updates
Open the **Battle Pilot Desk**, go to **Updates** and press **Check for updates**. It downloads the newest pack from here, checks the file, unpacks it and runs the installer (it asks before each step). Without the Desk: unzip the new pack over the old `GearSync_FriendPack` folder and follow the install steps again; only what is older gets upgraded.

## Undo or remove
- Each project has its own ROLLBACK (or REMOVE) BAT in its folder in the pack. For GearSync+, run them in this order: ROLLBACK_SQUADAUTO78, ROLLBACK_SQUADROLLS77, ROLLBACK_ODYSSEY75, ROLLBACK_GSGEAR70, ROLLBACK_LAC69, ROLLBACK_HASTE66, ROLLBACK_REHOOK72, then ROLLBACK_GEARSYNC73.
- From Battle Pilot v0.7.8, the Desk can also remove a project for you.

## If something says REVIEW
Nothing was changed. Send `GearSync\after_update_report.json` and the report it names.

## Credits
- The YunaUI look is based on YunaUI by Yunas - https://github.com/YunasXI/yunaui (GPL-3).
- Battle Pilot is GPL-3. Each add-on folder has its own license and notes.
- For the XI: Forever Offline server only. Not affiliated with Square Enix.
