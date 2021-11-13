[Xfce](https://www.xfce.org/) is a fast, stable, lightweight, and versatile desktop environment that is highly recommended, especially for older/lower-end computers, but also for getting every ounce of performance out of the latest and greatest machines.

## Customizations

GDL's Xfce environment is customized as follows:

- Thanks to [`xfce-superkey-git`](https://aur.archlinux.org/packages/xfce-superkey-git/), the Super key (a.k.a., Windows key) opens the Whisker Menu without any undesirable side effects. In addition, several keyboard shortcuts have been set up to use the Super key, including:
  - Super+Up: Maximize window.
  - Super+Down: Minimize window.
  - Super+Right/Left: Tile window to the right/left (Super can also be used with numpad keys for tiling to the corners and top/bottom of the screen).
  - Super+D: Show desktop.
  - Super+W: Launch default **w**eb browser.
  - Super+T: Launch default **t**erminal.
  - Shift+Super+T: Launch a fun alternative **t**erminal ([`cool-retro-term`](https://github.com/Swordfish90/cool-retro-term)).
  - Super+C: Launch **c**alculator (`galculator`).
  - Shift+Super+C: Launch GNOME **c**haracter map for convenient access to emojis and other special characters (`gnome-characters`).
  - Super+E: Launch text **e**ditor (`mousepad`).
  - Super+F: Launch **f**ile manager (`thunar`).
  - Super+S: Launch **s**ettings manager (`xfce4-settings-manager`).
  - Super+K: **K**ill selected window (`xkill`).
  - Super+L: **L**ock screen (`xflock4`).
- To avoid annoyance, the standard "alert bell/beep" is disabled and the behavior of highlighting text by holding the Shift key while using numpad keys is adjusted to suit most modern users' expectations. These settings occur at login courtesy of the [`.xprofile`](https://github.com/GoldenDrakeStudios/golden-drake-linux/blob/master/extra/xfce/.xprofile) file, which can be modified if desired. Settings for [IBus keyboard input](https://wiki.archlinux.org/title/IBus) are also added to `.xprofile` if any IBus software is selected during installation (e.g., for typing in Chinese, Japanese, or Korean).
- The default terminal emulator has been set to [`terminator`](https://wiki.archlinux.org/title/Terminator) to take advantage of its ability to split the terminal vertically (Ctrl+Shift+E) and horizontally (Ctrl+Shift+O). The Xfce terminal is still available as a backup and, of course, you can easily install your own favorite terminal.
- Visually, the environment is set up with a nice dark theme, a tasteful touch of red and gold here and there, and subtle window compositing effects, all of which can, like all settings and customizations, be changed to suit your personal taste and preferences.
- If a game exhibits screen-tearing or other issues that might be caused by the window compositor, disable/enable compositing via this keyboard shortcut (chosen to match KDE Plasma and to avoid anything likely to be typed by accident): Alt+Shift+F12.

## Software

In addition to all the [default GDL software](https://github.com/GoldenDrakeStudios/golden-drake-linux#software) and (most of) [`xfce4-goodies`](https://archlinux.org/groups/x86_64/xfce4-goodies/), the following packages are installed:

- [Atril](https://github.com/mate-desktop/atril) for viewing PDFs, comic books, and various other documents.
- [Audacious](https://audacious-media-player.org/) for listening to music and [Celluloid](https://celluloid-player.github.io/) ([mpv](https://mpv.io/)) for watching videos. [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) and [PipeWire](https://pipewire.org/) are installed along with all the [GStreamer](https://gstreamer.freedesktop.org/) multimedia plugins plus a soundfont for [MIDI](https://wiki.archlinux.org/title/MIDI) files.
- [Gcolor2](http://gcolor2.sourceforge.net/) for selecting on-screen colors.

## Notes

GDL's Xfce environment currently has the following minor limitations:

- Although there is a GUI for adjusting the time zone of the desktop clock, there isn't a GUI for changing the actual system time zone. If you ever need to change it, open a terminal and use this command: `timedatectl set-timezone [Region/City]` (use tab-completion to see available options).
- There is no GUI for creating additional user accounts. For advice on how to add a new user via the terminal, please refer to [this Arch Wiki page](https://wiki.archlinux.org/title/Users_and_groups#Example_adding_a_user).