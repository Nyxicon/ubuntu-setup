# ubuntu-setup
A collection of instructions and tips on which packages and applications I usually install on a fresh Ubuntu installation.

Basically a list, so I don't forget anything (: Not everything is always needed.

Follow from top to bottom, things like steam require curl, Jetbrains & AppImages require libfuse2, etc.

Maybe I will create an automated ansible yml setup from this at some point.

- - -

### During installation
Optionally select the following options to pre-install many useful things:

- Select 'Interactive installation'
- Select 'Extended selection'
- Select 'Install third-party software for graphics and Wi-Fi hardware'
- Select 'Download and install support for additional media formats'

These can also be manually picked and installed later if required.

- - -

### General settings

- Select dark mode
- Disable mouse acceleration
- Set correct power mode
- `gsettings set org.gnome.shell.extensions.dash-to-dock click-action 'previews'`

- - -

### Essential packages
- sudo apt install libfuse2 curl build-essential cmake

- - -

### Applications through apt
- sudo apt install vlc git gimp gedit
- OBS: https://obsproject.com/kb/linux-installation
- Brave: https://brave.com/linux/ (if chromium based browser required, prefer over chrome)

- - -

### Applications through snap
- sudo snap install pinta

- - -

### LibreWolf
Follow instructions at:
https://librewolf.net/installation/debian/

Add optional addons:
- https://addons.mozilla.org/en-US/firefox/addon/darkreader/
- https://addons.mozilla.org/en-US/firefox/addon/sponsorblock/
- https://addons.mozilla.org/en-US/firefox/addon/noscript/
- https://addons.mozilla.org/en-US/firefox/addon/csgofloat/

**Note**: Selling on CSFloat only works in Firefox since LibreWolf is too restrictive.

Removing shitty fandom web results:
- Select the dashboard in uBlock, go to My filters, add:
```
google.com##a[href*="fandom.com"]:upward(1)
google.com##a[href*="fandom.com"]:upward(.MjjYud)
```

- - -

### Firefox
Set duckduckgo as default search engine.

Install addons:
- https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/
- https://addons.mozilla.org/en-US/firefox/addon/csgofloat/

- - -

### Jetbrains
Prefer the toolbox over individual IDE's, follow instructions at:

https://www.jetbrains.com/help/toolbox-app/toolbox-app-silent-installation.html#tba_installation

- - -

### balenaEtcher

https://etcher.balena.io/#download-etcher

- - -

### Steam
Use official .deb package. Snap is broken as hell.
Requires curl.
https://store.steampowered.com/about/

- - -

### Spotify
https://www.spotify.com/us/download/linux/

- - -

### Discord
Use the official .deb package at: https://wiki.ubuntuusers.de/Discord/

Snap is(was?) pretty slow and at times broken. 

- - -

### Sunshine
- Download the correct .deb package from: https://github.com/moonlight-stream/moonlight-qt/releases
- touch sunshine.service
- Add the following entry:
```
[Unit]
Description=Self-hosted game stream host for Moonlight
StartLimitIntervalSec=500
StartLimitBurst=5

[Service]
ExecStartPre=/bin/sleep 5
ExecStart=/usr/bin/sunshine
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=xdg-desktop-autostart.target
```
- sudo mv sunshine.service /etc/systemd/system

Reload systemd services:
- sudo systemctl daemon-reload
- sudo systemctl enable sunshine.service
- sudo systemctl start sunshine.service

- - -

### Moonlight
Replace [Moonlight] with the AppImage name.

Install the AppImage as system wide binary:
- Download the AppImage: https://moonlight-stream.org
- sudo mv [Moonlight].AppImage /usr/local/bin
- sudo ln -s /usr/local/bin/[Moonlight].AppImage /usr/local/bin/moonlight

Configure moonlight icon:
- Download Moonlight icon: https://www.steamgriddb.com/icon/14925
- sudo mv moonlight.png /usr/share/icons/hicolor/256x256/apps

Create dekstop app:
- touch moonlight.desktop
- Add the following entry:
```
[Desktop Entry]
Name=Moonlight
Comment=Moonlight Game Streaming
Exec=/usr/local/bin/moonlight
Icon=/usr/share/icons/hicolor/256x256/apps/moonlight.png
Terminal=false
Type=Application
Categories=Game;Utility;
StartupNotify=true
```
- sudo mv moonlight.desktop /usr/share/applications/
- sudo chmod +x /usr/share/applications/moonlight.desktop

- - -

### Celeste Everest
- Install Celeste Everest to `./local/share/Celeste-Everest`: https://everestapi.github.io/#installing-everest
- Navigate to the installation directory and add a script `run.sh`:
```
#!/bin/bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
trap 'sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=1' EXIT
/home/<user>/.local/share/Celeste-Olympus/olympus
```
- Add desktop application in `~/.local/share/applications` called `Celeste-Everest.desktop`:
```
[Desktop Entry]
Version=1.0
Type=Application
Name=Celeste Everest
Comment=Runs Celeste Everest mod
Exec=/home/noah/.local/share/Celeste-Olympus/run.sh
Terminal=true
Categories=Utility;
```
- Optionally include a icon using: `Icon=/home/<user>/.local/share/icons/celeste-everest.png` (https://everestapi.github.io/logo.png)
- Run: `update-desktop-database ~/.local/share/applications`

- - -

### Minecraft
Download the .deb package at: https://www.minecraft.net/en-us/download

Alternatively use PrismLauncher: https://prismlauncher.org/download/

[Add AppImage setup similar to Moonlight]
