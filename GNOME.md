[GNOME](https://www.gnome.org/) is a modern, clean, and elegant desktop environment (DE). It's a bit resource-heavy and not as easily customizable as other DEs, but the unique experience it provides is sleek, cohesive, and efficient and [extensions](https://extensions.gnome.org/) are available for increased options and functionality. If you have a powerful PC and love smooth, minimalist design, this might be the perfect DE for you!

[![Screenshot of GDL's GNOME environment](images/gdl-gnome-small.jpg)](images/gdl-gnome.jpg "GNOME. Click to enlarge!")

## Customizations

- Red-and-black theme ([Matcha Dark Aliz](https://aur.archlinux.org/packages/matcha-gtk-theme)), neon icons ([BeautyLine](https://aur.archlinux.org/packages/beautyline)), and a golden cursor ([Breeze Amber](https://kver.wordpress.com/2015/01/09/curses-i-mean-cursors/)).
- Keyboard shortcuts:

| Shortcut                                       | Effect                                                                                                   |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| <kbd>Super</kbd>+<kbd>D</kbd>                  | Show desktop.                                                                                            |
| <kbd>Super</kbd>+<kbd>W</kbd>                  | Launch default web browser.                                                                              |
| <kbd>Super</kbd>+<kbd>T</kbd>                  | Launch default terminal (`terminator`).                                                                  |
| <kbd>Shift</kbd>+<kbd>Super</kbd>+<kbd>T</kbd> | Launch a fun alternative terminal ([`cool-retro-term`](https://github.com/Swordfish90/cool-retro-term)). |
| <kbd>Super</kbd>+<kbd>F</kbd>                  | Launch file manager (`nautilus`).                                                                        |
| <kbd>Super</kbd>+<kbd>E</kbd>                  | Launch text editor (`gedit`).                                                                            |
| <kbd>Super</kbd>+<kbd>C</kbd>                  | Launch calculator (`gnome-calculator`).                                                                  |
| <kbd>Shift</kbd>+<kbd>Super</kbd>+<kbd>C</kbd> | Launch GNOME character map to access emojis and other special characters (`gnome-characters`).           |
| <kbd>Super</kbd>+<kbd>S</kbd>                  | Launch settings manager.                                                                                 |
| <kbd>Super</kbd>+<kbd>K</kbd>                  | Kill selected window (Xorg only).                                                                        |
| <kbd>Super</kbd>+<kbd>L</kbd>                  | Lock screen.                                                                                             |

- [Terminator](https://wiki.archlinux.org/title/Terminator) is set as the default terminal emulator to take advantage of its ability to split vertically (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd>) and horizontally (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd>). The [GNOME Terminal](https://gitlab.gnome.org/GNOME/gnome-terminal) is still available as a backup and, of course, you can easily install your own favorite terminal.
- Finally, the behavior of highlighting text by holding <kbd>Shift</kbd> while using numpad keys is adjusted to suit most modern users' expectations.

## Software

In addition to the [default GDL software](https://github.com/GoldenDrakeStudios/golden-drake-linux#software), the following packages are installed:

- The entire [`gnome`](https://archlinux.org/groups/x86_64/gnome/) group, including:
  - [Baobab](https://wiki.gnome.org/Apps/DiskUsageAnalyzer) for analyzing disk usage.
  - [Cheese](https://wiki.gnome.org/Apps/Cheese) for taking webcam pictures/video with various filters.
  - [Epiphany](https://wiki.gnome.org/Apps/Web) for surfing the web.
  - [Eye of GNOME (eog)](https://wiki.gnome.org/Apps/EyeOfGnome) for viewing images.
  - [GNOME Disk Utility](https://wiki.gnome.org/Apps/Disks) for managing storage devices.
  - [GNOME Software](https://wiki.gnome.org/Apps/Software) for discovering new apps of interest. Installation and updates should still be handled via terminal (`pacman` or `yay`).
- A few GNOME extensions, including:
  - [App Indicator](https://extensions.gnome.org/extension/615/appindicator-support/)
  - [Dash to Panel](https://extensions.gnome.org/extension/1160/dash-to-panel/)
  - [Pano](https://extensions.gnome.org/extension/5278/pano/) (next-gen clipboard manager)
- A handful of casual GNOME games:
  - [Mines](https://wiki.gnome.org/Apps/Mines)
  - [Nibbles](https://wiki.gnome.org/Apps/Nibbles)
  - [Sudoku](https://wiki.gnome.org/Apps/Sudoku)
  - [Iagno](https://wiki.gnome.org/Apps/Reversi) (Reversi/Othello)
  - [Quadrapassel](https://wiki.gnome.org/Apps/Quadrapassel) (Tetris clone)
- [Variety](https://peterlevi.com/variety/) for wallpaper slideshow functionality.
- [Gcolor3](https://www.hjdskes.nl/projects/gcolor3/) for selecting on-screen colors.
- [GDM Settings](https://gdm-settings.github.io) to customize the login screen.

## Notes

- Some options unavailable in GNOME Settings may be found in GNOME Tweaks or GNOME Extensions.
