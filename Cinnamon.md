[Cinnamon](https://cinnamon-spices.linuxmint.com/) is an excellent desktop environment that strikes a nice balance: it's more customizable (and lighter) than GNOME and more feature-rich (and modern) than Xfce, but won't "overwhelm" you with options the way KDE Plasma might. For users accustomed to Windows environments, this is a great choice.

## Customizations

- Red-and-black theme ([Matcha Dark Aliz](https://github.com/vinceliuice/Matcha-gtk-theme)) paired with golden icons ([Surfn Numix](https://github.com/erikdubois/Surfn)) and a golden cursor ([Breeze Amber](https://kver.wordpress.com/2015/01/09/curses-i-mean-cursors/)).
- A few "spices" (applets) are pre-installed and configured, including:
  - CPU Temperature Indicator
  - Color Picker
  - World Clock Calendar (to replace the more basic clock/calendar)
  - Spices Update (to assist in updating applets and other "spices")
- Keyboard shortcuts:
  - **Super+Up**: Maximize window.
  - **Super+Down**: Un-maximize window.
  - **Super+H**: Minimize (**h**ide) window.
  - **Super+Right/Left**: Tile window to the right/left.
  - **Shift+MonitorBrightnessDown/Up**: Decrease/increase opacity of active window (opacity can also be adjusted by scrolling the **mouse wheel** on the window's title bar).
  - **Super+D**: Show desktop.
  - **Super+W**: Launch default **w**eb browser.
  - **Super+T**: Launch default **t**erminal.
  - **Shift+Super+T**: Launch a fun alternative **t**erminal ([`cool-retro-term`](https://github.com/Swordfish90/cool-retro-term)).
  - **Super+C**: Launch **c**alculator (`gnome-calculator`).
  - **Shift+Super+C**: Launch GNOME **c**haracter map to access emojis and other special characters (`gnome-characters`).
  - **Super+E**: Launch text **e**ditor (`xed`).
  - **Super+F**: Launch **f**ile manager (`nemo`).
  - **Super+S**: Launch **s**ettings manager.
  - **Super+K**: **K**ill selected window (`xkill`).
  - **Super+L**: **L**ock screen.
- The default terminal emulator has been set to [`terminator`](https://wiki.archlinux.org/title/Terminator) to take advantage of its ability to split the terminal vertically (**Ctrl+Shift+E**) and horizontally (**Ctrl+Shift+O**).
- Finally, the behavior of highlighting text by holding the **Shift** key while using **numpad keys** is adjusted to suit most modern users' expectations.

## Software

In addition to all the [default GDL software](https://github.com/GoldenDrakeStudios/golden-drake-linux#software), the following packages are installed:

- [Xreader](https://github.com/linuxmint/xreader) for viewing PDFs, comic books, and various other documents.
- [Xviewer](https://github.com/linuxmint/xviewer) for viewing images.
- [Clipit](https://github.com/CristianHenzel/ClipIt/) to serve as a clipboard manager (with history-saving turned off by default).
- [Cheese](https://wiki.gnome.org/Apps/Cheese) for taking webcam pictures/video with various filters.
- A few casual GNOME games:
  - [Mines](https://wiki.gnome.org/Apps/Mines)
  - [Nibbles](https://wiki.gnome.org/Apps/Nibbles)
  - [Sudoku](https://wiki.gnome.org/Apps/Sudoku)
  - [Iagno](https://wiki.gnome.org/action/show/Apps/Reversi) (Reversi/Othello)
  - [Quadrapassel](https://wiki.gnome.org/Apps/Quadrapassel) (Tetris clone)
- [Audacious](https://audacious-media-player.org/) for listening to music and [Celluloid](https://celluloid-player.github.io/) ([mpv](https://mpv.io/)) for watching videos. [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) and [PipeWire](https://pipewire.org/) are installed along with all the [GStreamer](https://gstreamer.freedesktop.org/) multimedia plugins plus a soundfont for [MIDI](https://wiki.archlinux.org/title/MIDI) files.
- The [Transmission](https://transmissionbt.com/) BitTorrent client (GTK+ version).
- [GNOME Software](https://gitlab.gnome.org/GNOME/gnome-software) for discovering new (non-AUR) apps to install.

## Notes

- [GNOME Software](https://gitlab.gnome.org/GNOME/gnome-software) works well for installing/uninstalling apps, but the "Updates" feature doesn't work in Cinnamon. To update your system, type `yay` in a terminal.