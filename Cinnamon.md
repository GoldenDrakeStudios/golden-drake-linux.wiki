[Cinnamon](https://cinnamon-spices.linuxmint.com/) is an excellent desktop environment that strikes a nice balance: it's lighter and more customizable than GNOME and more modern and feature-rich than Xfce, yet it won't overwhelm you with options the way KDE Plasma might. If you just want a convenient, traditional environment and don't need lots of bells and whistles, this could be the perfect fit!

[![Screenshot of GDL's Cinnamon environment](images/gdl-cinnamon-small.jpg)](images/gdl-cinnamon.jpg)

## Customizations

- Red-and-black theme ([Matcha Dark Aliz](https://github.com/vinceliuice/Matcha-gtk-theme)) paired with golden icons ([Surfn Numix](https://github.com/erikdubois/Surfn)) and a golden cursor ([Breeze Amber](https://kver.wordpress.com/2015/01/09/curses-i-mean-cursors/)).
- A few "spices" (applets) are pre-installed and configured, including:
  - [CPU Temperature Indicator](https://cinnamon-spices.linuxmint.com/applets/view/106)
  - [Color Picker](https://cinnamon-spices.linuxmint.com/applets/view/179)
  - [World Clock Calendar](https://cinnamon-spices.linuxmint.com/applets/view/108) (to replace the more basic clock/calendar)
  - [Spices Update](https://cinnamon-spices.linuxmint.com/applets/view/309) (to assist in updating applets and other "spices")
- Keyboard shortcuts:
  - <kbd>Super</kbd>+<kbd>↑</kbd>: Maximize window.
  - <kbd>Super</kbd>+<kbd>↓</kbd>: Un-maximize window.
  - <kbd>Super</kbd>+<kbd>H</kbd>: Minimize (**h**ide) window.
  - <kbd>Super</kbd>+<kbd>←</kbd>/<kbd>→</kbd>: Tile window to the left/right.
  - <kbd>Shift</kbd>+<kbd>🔆⇧</kbd>/<kbd>🔅⇩</kbd>(monitor brightness up/down): Increase/decrease window opacity (alternatively, scroll the mouse wheel on the window's title bar).
  - <kbd>Super</kbd>+<kbd>D</kbd>: Show **d**esktop.
  - <kbd>Super</kbd>+<kbd>W</kbd>: Launch default **w**eb browser.
  - <kbd>Super</kbd>+<kbd>T</kbd>: Launch default **t**erminal (`terminator`).
  - <kbd>Shift</kbd>+<kbd>Super+T</kbd>: Launch a fun alternative **t**erminal ([`cool-retro-term`](https://github.com/Swordfish90/cool-retro-term)).
  - <kbd>Super</kbd>+<kbd>C</kbd>: Launch **c**alculator (`gnome-calculator`).
  - <kbd>Shift</kbd>+<kbd>Super+C</kbd>: Launch GNOME **c**haracter map to access emojis and other special characters (`gnome-characters`).
  - <kbd>Super</kbd>+<kbd>E</kbd>: Launch text **e**ditor (`xed`).
  - <kbd>Super</kbd>+<kbd>F</kbd>: Launch **f**ile manager (`nemo`).
  - <kbd>Super</kbd>+<kbd>S</kbd>: Launch **s**ettings manager.
  - <kbd>Super</kbd>+<kbd>K</kbd>: **K**ill selected window (`xkill`).
  - <kbd>Super</kbd>+<kbd>L</kbd>: **L**ock screen.
- The default terminal emulator has been set to [Terminator](https://wiki.archlinux.org/title/Terminator) to take advantage of its ability to split the terminal vertically (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd>) and horizontally (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd>).
- Finally, the behavior of highlighting text by holding <kbd>Shift</kbd> while using numpad keys is adjusted to suit most modern users' expectations.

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
- [GNOME Software](https://gitlab.gnome.org/GNOME/gnome-software) for discovering new (non-AUR) apps to install.

## Notes

- [GNOME Software](https://gitlab.gnome.org/GNOME/gnome-software) works well for installing/uninstalling apps, but the "Updates" feature may not work in Cinnamon. To update your system, type `yay` in a terminal.
