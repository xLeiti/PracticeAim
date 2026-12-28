# PracticeAim

A lightweight standalone config + cs_script for **Counter-Strike 2**, extracted from [**PracticeUtils**](https://github.com/xLeiti/PracticeUtils) and built only with tools provided by Valve. See if your movement and your shots fit together.

> **Author:** Leiti

PracticeAim works on any map. The Strafe-Graph draws your speed of the last 5 seconds with every shot, hit and jump on it: you see whether you stopped in time before you shot, how much speed your bhops kept and how many perfs you hit in a row. Further features include a Keypress-Overlay, damage logging, floating damage numbers and a spread circle where your bullets go.


<img width="2560" height="1440" alt="20261228194957_1" src="https://github.com/user-attachments/assets/2d105113-e494-456f-964f-ef07ec1e07c4" />


## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [**Installation**](#installation)
- [Controls](#controls)
- [Host and other players](#host-and-other-players)
- [Commands](#commands)
- [Settings](#settings)
- [**FAQ**](#faq)
- [Pricing](#pricing)
- [Shoutouts](#shoutouts)
- [Links](#links)

---

## Features

- **Strafe graph**: your speed over the last 5 seconds, colored by whether you could shoot accurately. Every shot is marked (accurate, inaccurate or a hit), every jump shows whether it gained speed, plus your top speed and perfs in a row. Every player on the server has their own.
- **Low FPS mode**: a simpler strafe graph that is drawn half as often.
- **Keypress overlay**: your keys, speed and position on screen, wherever you want it.
- **Damage logging**: every hit with weapon, damage and hit group in a message feed. The settings menu keeps the last 200 messages.
- **Floating damage numbers**: over the players that were hurt, in six colors.
- **Show spread**: your weapon's true inaccuracy and spread where your bullets go, with a static crosshair in the center.
- **Show custom impacts**: a glowing dot where your bullets hit, green if the shot was accurate and red if not. You also see it through walls.
- **Settings menu**: every setting with a description, the message history and the changelog.

---

## Installation

### 0. Download PracticeAim

On this page, click the green **Code** button and choose **Download ZIP**.

<img width="1280" height="720" alt="0-download-zip (1)" src="https://github.com/user-attachments/assets/4f1da812-afb7-4c4e-ac7e-47a25fdc2905" />

### 1. Open the game properties

In your Steam **Library**, right-click **Counter-Strike 2** and choose **Properties...**

<img width="1280" height="720" alt="1-open-properties (1)" src="https://github.com/user-attachments/assets/3febd512-de4e-4c71-a149-d64012b9a554" />

### 2. Add the launch options

On the **General** tab, scroll down to **Launch Options** and add:

```
-disable_workshop_command_filtering +exec practiceaim/main
```

`-disable_workshop_command_filtering` is required for the script to work on workshop maps.

<img width="1280" height="720" alt="2-launch-options (2)" src="https://github.com/user-attachments/assets/527544dc-5fe8-49bb-9838-24adafb7e19f" />

### 3. Open the game folder

Still in Properties, go to **Installed Files** and click **Browse...**

<img width="1280" height="720" alt="3-browse-files (1)" src="https://github.com/user-attachments/assets/a42a3d5a-2fc5-432c-a35d-396489d320d2" />

### 4. Go to the `cfg` folder

Open **`game`** → **`csgo`** → **`cfg`**.

With a default Steam install, the full path is:

```
C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg
```

<img width="1280" height="720" alt="4-open-cfg-folder (1)" src="https://github.com/user-attachments/assets/164a7616-ad6c-40fd-8251-ff6a5857c28b" />

### 5. Copy the `practiceaim` folder

Open the downloaded zip and drag the **`practiceaim`** folder into `cfg`.

<img width="1280" height="720" alt="5-copy-practiceaim (1)" src="https://github.com/user-attachments/assets/8732ce44-a48c-4e82-9835-cb43a9e2d366" />

> [!IMPORTANT]
> Make sure `main.cfg` sits directly inside `cfg\practiceaim\` and not in a nested folder like `cfg\practiceaim\practiceaim\`.

### 6. Open `main.cfg`

Open **`cfg\practiceaim\main.cfg`** in the text editor of your choice. We use VS Code: right-click `main.cfg` → **Open with Code**.

<img width="1280" height="720" alt="6-open-main-cfg (1)" src="https://github.com/user-attachments/assets/4fbe8f84-aedc-4573-8698-f3a6741157a3" />

### 7. Set your start key

Search the file for **`<YOUR_`** (<kbd>Ctrl</kbd> + <kbd>F</kbd>) and replace the placeholder, including the `< >`, with any free key.

```diff
- bind "<YOUR_KEY>" ";+practiceaim"
+ bind "m" ";+practiceaim"
```

<img width="1280" height="720" alt="7-edit-binds (1)" src="https://github.com/user-attachments/assets/4b18203d-84dc-4e28-af77-4c2480479ea5" />

Save the file. That's it. Start Counter-Strike 2 and the config loads automatically.

Join an offline map and press your `+practiceaim` key. Press it again to restart PracticeAim. Enjoy!

---

## Controls

Press **[RELOAD]** to open the settings menu. If you'd rather use another key, turn off `reload_open_settings` and bind `pa_menu` instead.

| Key | Action |
|---|---|
| [RELOAD] | Opens and closes the settings menu. While you move an overlay: puts it back. |
| ESC | Closes the settings menu. While you move an overlay: puts it back. |
| [USE] | While you move an overlay: keeps the new position. |

Almost everything also has a console command. Type `practiceaim` in the console for the full list.

---

## Host and other players

The settings menu and the console commands are host only. The settings apply to the whole server: if you turn the strafe graph off, it's off for everybody.

| Feature | Host | Other players |
|---|---|---|
| Settings menu, console commands | yes | no |
| Strafe graph | own speed, or the watched player's while spectating | own speed, or the watched player's while spectating |
| Move the strafe graph | yes | no, always at the default position |
| Keypress overlay | own keys, or the watched player's while spectating | no |
| Damage lines, floating damage numbers | everybody's | everybody's |
| Show spread, show game decals | yes | no |
| Show custom impacts | everybody's | everybody's |

---

## Commands

| Command | Description |
|---|---|
| `+practiceaim` | Starts PracticeAim. Again: restarts it. |
| `practiceaim` | Lists all commands. |
| `-practiceaim` | Removes every entity the script created. |
| `pa_menu [on/off]` | Opens or closes the settings menu. |
| `-pa_menu` | Closes the settings menu. MOVE or the export bar closes first. |
| `pa_settings` | Lists all settings with their values. |
| `pa_settings --<setting> <value> ...` | Changes settings (see [Settings](#settings)). |
| `pa_strafegraph [on/off]` | Everybody's strafe graph. |
| `pa_keypresses [on/off]` | The keypress overlay. |
| `pa_printdamage [on/off]` | Damage lines in the message feed. |

On/off arguments take `on`/`off`, `true`/`false`, `yes`/`no` or `1`/`0`; without one the toggle flips.

---

## Settings

Change them in the settings menu, or with `pa_settings --<setting> <value>`. To keep them, export them from the settings menu (EXPORT SETTINGS) into `settings.log`, which runs at every map start.

| Setting | Default | Values | Description |
|---|---|---|---|
| **DAMAGE** | | | |
| `print_damage` | on | on/off | Damage lines. |
| `message_lifetime` | 8 | 1-60 s | How long a line stays in the message feed. |
| `floating_damage_text` | on | on/off | Floating damage numbers. |
| `floating_damage_color` | 0 | 0-5 | Their color: red, white, yellow, orange, lime, cyan. |
| **STRAFE GRAPH** | | | |
| `strafe_graph` | on | on/off | Your speed of the last 5 s, with your shots and jumps rated. |
| `strafe_graph_x` | 0 | -2047 to 2047 | Your graph's position right of its default place (set it with MOVE in the settings menu). |
| `strafe_graph_y` | 0 | -2047 to 2047 | Your graph's position below its default place. |
| `strafe_graph_low_fps` | off | on/off | A simpler version for more fps, drawn half as often and without blur, fill and faded edges. |
| `strafe_graph_footsteps` | on | on/off | A blue line at 135 u/s, the speed from which your steps can be heard. |
| `strafe_graph_pause` | off | on/off | Stops after 0.5 s standing still, so your last movement stays in view. |
| **KEYPRESS OVERLAY** | | | |
| `keypresses` | on | on/off | Your keys, speed and position. |
| `keypresses_x` | 0 | -2047 to 2047 | Overlay position right of its default place (set it with MOVE in the settings menu). |
| `keypresses_y` | 0 | -2047 to 2047 | Overlay position below its default place. |
| **CROSSHAIR** | | | |
| `show_spread` | off | on/off | Your weapon's true inaccuracy and spread where your bullets go, with a static crosshair in the center (`weapon_debug_spread_show`). |
| **IMPACTS** | | | |
| `show_game_decals` | on | on/off | Show the game's bullet holes and blood (`r_csgo_render_decals`). Only changes your own screen. |
| `show_impacts` | off | on/off | A glowing dot where the bullets of players and bots hit, visible through walls: green for an accurate shot, red for an inaccurate one. |
| `impact_mode` | first | first/all/last (0-2) | Shows a dot at a bullet's first impact, at all of its impacts or only at its last impact. |
| `impact_double_brightness` | off | on/off | Two effects on top of each other for every dot, so it is twice as bright. |
| `impact_stay` | 1 | 0-5 s | How long the last dot stays when no bullet follows. |
| `impact_trail` | 0.1 | 0-0.5 s | How long older dots take to fade out once the next bullet hits. With an AK, 0.1 shows one older dot, 0.3 three and 0.5 five. |
| `impact_fade` | 0.5 | 0-2 s | How long the last dot takes to fade out after it has stayed. |
| **SETTINGS MENU** | | | |
| `reload_open_settings` | on | on/off | [RELOAD] opens the settings menu. Off: bind `pa_menu` to a key instead. |
| `esc_close_settings` | on | on/off | ESC closes the settings menu. Off: bind `-pa_menu` to a key instead. |

---

## FAQ

**Q1: Is it safe to use PracticeAim?**

> Yes. PracticeAim is built completely with tools provided by Valve. It requires sv_cheats 1 to work, so it's limited to your local practice server.

**Q2: Does it work on workshop maps?**

> Yes, with the launch option `-disable_workshop_command_filtering`.

**Q3: I get an error when trying to `exec practiceaim/main`, or when starting the game...?**

> If you get the following error, you put the practiceaim folder in the wrong location.
>
> ```
> exec practiceaim/main
> [InputService] exec: couldn't exec '{*}cfg/practiceaim/main.cfg', unable to read file
> ```
>
> Most likely you accidentally placed it in the directory for the old game CS:GO (instead of CS2).
>
> `..\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\practiceaim` ✅
>
> `..\steamapps\common\Counter-Strike Global Offensive\csgo\cfg\practiceaim` ❌
>
> `..\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\practiceaim\practiceaim` ❌
>
> `..\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\practiceaim-main\practiceaim` ❌
>
> If you are on Linux, make sure you wrote `exec practiceaim/main` correctly, as it is case-sensitive.

**Q4: How do I read the strafe graph?**

> - **Lines**: green is the speed up to which your gun is accurate (34% of its top speed), blue is the speed from which your steps can be heard, grey is your gun's top speed.
> - **Colors**: white is slow enough to shoot accurately. Faster turns yellow, then red, and purple above your gun's top speed.
> - **Shots**: a green circle was accurate, a green + was accurate and hit a player, a red × was inaccurate. Shots in the air or right after landing are inaccurate too.
> - **Jumps**: the arrow under the graph is green if the bhop gained speed (a perf), yellow if it kept it and red if it lost speed. White is a jump without a bhop before it.
> - **Numbers on the right**: the highest speed in view, your speed now and your perfs in a row.

**Q5: The strafe graph costs me too much fps. What can I do?**

> Turn on Low FPS mode in the settings menu.

**Q6: Does it support multiplayer? Can my friends join me?**

> Yes. Everybody gets their own strafe graph and sees the damage lines and the floating damage numbers. The settings menu and the console commands are limited to the host. See [Host and other players](#host-and-other-players).

**Q7: Can I reposition the keypress overlay or the strafe graph?**

> Yes. In the settings menu, click MOVE. Pick up the box, move the mouse, click to drop it, and press [USE] to confirm.

**Q8: My settings are gone after a restart. How do I keep them?**

> Open the settings menu and click EXPORT SETTINGS. The script writes your changed settings into the console. Save them as `settings.log` in `cfg\practiceaim` with the console's "Save to Log" feature, then click TEST to check the file. From then on it runs at every map start.

**Q9: How do I see all commands?**

> Type `practiceaim` in the console. Every command can be bound to a key.

**Q10: Can I install it together with PracticeUtils?**

> Yes. Load PracticeAim first in your launch options: `+exec practiceaim/main +exec practiceutils/main`. Only start one of them at a time, since both open with [RELOAD].

**Q11: I found a bug or have an idea. Where do I go?**

> For bugs, open an issue here on GitHub and attach your console log and a screenshot/recording. For feature discussions join [CSAFAP Discord](https://discord.com/invite/FdRTp3XaCG).

---

## Pricing

**PracticeAim is strictly non-commercial, so absolutely free!**

I've created this project as an easy-to-install and easy-to-use alternative to all the subscription-based practice tools, which are usually written in CounterStrikeSharp.

If you want to support this passion project, feel free to leave a star on this repo.

If you insist on leaving a donation: [**Steam Trade Link**](https://steamcommunity.com/tradeoffer/new/?partner=147615456&token=BeNwKutA)

Huge thanks to Becke for supporting this project with a donation 🤍

## Shoutouts

| | |
|---|---|
| [**.FNScence**](https://www.youtube.com/@FNScence) | Check out the 'CSAFAP HUB' website and his YouTube channel for hundreds of grenade lineups and advanced strategies! His work brought me into CS2 configs. |
| [**SneakyBikiMeh**](https://github.com/sneakybikimeh) | Helped a lot with feedback, ideas and styling. Watch out for 'Pragwee' - another cfg + cs_script project pushing the limits of what's possible. |
| [**Mii Fanboy**](https://www.youtube.com/@miifanboy) | Check out his cs_script tutorial series on YouTube. Episode 10 'Run your scripts in any map easily' inspired me to create PracticeAim & PracticeUtils. |
| [**ValveResourceFormat**](https://github.com/ValveResourceFormat) | Thanks to all the people working on the 'Source 2 Viewer'. Developing this script wouldn't be possible without their amazing work. |
| [**HOUNGOUNGAGNE**](https://www.youtube.com/@HOUNGOUNGAGNE69) | Our strafe graph is heavily inspired by HOUNGOUNGAGNE's COPE. Check out his YouTube channel and his amazing COPE workshop map. |
| [**Aveyo**](https://github.com/AveYo) | I learned some advanced console tech from his cfgs. The logflag toggle is stolen from his benchmark config. |
| **LLMs** | DeepSeek and Claude were used to speed up the development. |

## Links

| | |
|---|---|
| [**PracticeUtils**](https://github.com/xLeiti/PracticeUtils) | Do you want to train utility instead? Download PracticeUtils - a free practice sandbox for Counter-Strike 2. |
| [**DISCORD**](https://discord.com/invite/FdRTp3XaCG) | For discussions and questions about PracticeAim join the CSAFAP discord server. Read the rules and behave. |
| [**YOUTUBE**](https://www.youtube.com/@xLeiti) | Here you can see new WIP features before they get officially released to PracticeAim. |
| [**CSAFAP HUB**](https://csafap.com) | The all-in-one CS2 library for meta nades, strategies, instant cheat sheets, gameplay guides and much more. |

---

[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-lightgrey.svg)](https://polyformproject.org/licenses/noncommercial/1.0.0)
