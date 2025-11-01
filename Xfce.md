[Xfce](https://www.xfce.org/) is an especially fast, stable, and lightweight desktop environment which, though old-fashioned in some ways, is highly customizable and offers most (though not quite all) of the features a typical modern user expects. As such, it's particularly well-suited for experienced Linux users hoping to breathe new life into a lower-end PC or get every ounce of performance out of a higher-end machine!

[![Screenshot of GDL's Xfce environment](images/gdl-xfce-small.jpg)](images/gdl-xfce.jpg "Xfce. Click to enlarge!")

## Customizations

- Red-and-black theme ([Matcha Dark Aliz](https://aur.archlinux.org/packages/matcha-gtk-theme)), neon icons ([BeautyLine](https://aur.archlinux.org/packages/beautyline)), and a golden cursor ([Breeze Amber](https://kver.wordpress.com/2015/01/09/curses-i-mean-cursors/)).
- Thanks to [`xfce-superkey-git`](https://aur.archlinux.org/packages/xfce-superkey-git/), the <kbd>Super</kbd> key (a.k.a., <kbd>Windows</kbd> key) opens the Whisker Menu without any undesirable side effects (only for Xorg, however, not Wayland). In addition, several keyboard shortcuts are set up to use the <kbd>Super</kbd> key:

| Shortcut                                       | Effect                                                                                                                                     |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| <kbd>Super</kbd>+<kbd>↑</kbd>                  | Maximize window.                                                                                                                           |
| <kbd>Super</kbd>+<kbd>↓</kbd>                  | Minimize window.                                                                                                                           |
| <kbd>Super</kbd>+<kbd>←</kbd>/<kbd>→</kbd>     | Tile window to the left/right (<kbd>Super</kbd> can also be used with numpad keys for tiling to the corners and top/bottom of the screen). |
| <kbd>Super</kbd>+<kbd>D</kbd>                  | Show desktop.                                                                                                                              |
| <kbd>Super</kbd>+<kbd>W</kbd>                  | Launch default web browser.                                                                                                                |
| <kbd>Super</kbd>+<kbd>F</kbd>                  | Launch default file manager (`thunar`).                                                                                                    |
| <kbd>Super</kbd>+<kbd>T</kbd>                  | Launch default terminal (`terminator`).                                                                                                    |
| <kbd>Shift</kbd>+<kbd>Super</kbd>+<kbd>T</kbd> | Launch a fun alternative terminal ([`cool-retro-term`](https://github.com/Swordfish90/cool-retro-term)).                                   |
| <kbd>Super</kbd>+<kbd>E</kbd>                  | Launch text editor (`mousepad`).                                                                                                           |
| <kbd>Super</kbd>+<kbd>C</kbd>                  | Launch calculator (`galculator`).                                                                                                          |
| <kbd>Shift</kbd>+<kbd>Super</kbd>+<kbd>C</kbd> | Launch GNOME character map to access emojis and other special characters (`gnome-characters`).                                             |
| <kbd>Super</kbd>+<kbd>S</kbd>                  | Launch settings manager (`xfce4-settings-manager`).                                                                                        |
| <kbd>Super</kbd>+<kbd>K</kbd>                  | Kill selected window (Xorg only).                                                                                                          |
| <kbd>Super</kbd>+<kbd>L</kbd>                  | Lock screen (`xflock4`).                                                                                                                   |

- Screenshot shortcuts are also expanded and improved, bypassing the GUI:

| Shortcut                                           | Effect                                              |
| -------------------------------------------------- | --------------------------------------------------- |
| <kbd>PrtScr</kbd>                                  | Save fullscreen screenshot to Pictures folder.      |
| <kbd>Ctrl</kbd>+<kbd>PrtScr</kbd>                  | Copy fullscreen screenshot to clipboard.            |
| <kbd>Alt</kbd>+<kbd>PrtScr</kbd>                   | Save active window screenshot to Pictures folder.   |
| <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>PrtScr</kbd>   | Copy active window screenshot to clipboard.         |
| <kbd>Shift</kbd>+<kbd>PrtScr</kbd>                 | Save selected region screenshot to Pictures folder. |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>PrtScr</kbd> | Copy selected region screenshot to clipboard.       |

- If a game exhibits screen-tearing or other issues that might be caused by the window compositor, disable/enable compositing via this keyboard shortcut (chosen to match KDE Plasma and avoid anything likely to be typed by accident): <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>F12</kbd>.
- With compositing enabled, the opacity of (some) windows can be decreased/increased by holding <kbd>Alt</kbd> while scrolling the mouse wheel on the window's title bar.
- [Terminator](https://wiki.archlinux.org/title/Terminator) is set as the default terminal emulator to take advantage of its ability to split vertically (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd>) and horizontally (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd>). The [Xfce Terminal](https://docs.xfce.org/apps/terminal/start) is still available as a backup and, of course, you can easily install your own favorite terminal.
- To avoid annoyance, the standard "alert bell/beep" is disabled and the behavior of highlighting text by holding <kbd>Shift</kbd> while using numpad keys is adjusted to suit most modern users' expectations. These settings occur at login courtesy of the [`.xprofile`](https://github.com/GoldenDrakeStudios/golden-drake-linux/blob/master/extra/xfce/.xprofile) file, which can be modified if desired. Settings for [IBus keyboard input](https://wiki.archlinux.org/title/IBus) are also added to `.xprofile` if any IBus software is selected during installation (e.g., for typing in Chinese, Japanese, or Korean).

## Software

In addition to all the [default GDL software](https://github.com/GoldenDrakeStudios/golden-drake-linux#software), the following packages are installed:

- Most of the [`xfce4-goodies`](https://archlinux.org/groups/x86_64/xfce4-goodies/) group, including [Ristretto](https://docs.xfce.org/apps/ristretto/) for viewing images.
- [Cheese](https://wiki.gnome.org/Apps/Cheese) for taking webcam pictures/video with various filters.
- A few casual GNOME games:
  - [Mines](https://wiki.gnome.org/Apps/Mines)
  - [Nibbles](https://wiki.gnome.org/Apps/Nibbles)
  - [Sudoku](https://wiki.gnome.org/Apps/Sudoku)
  - [Iagno](https://wiki.gnome.org/action/show/Apps/Reversi) (Reversi/Othello)
  - [Quadrapassel](https://wiki.gnome.org/Apps/Quadrapassel) (Tetris clone)
- [Gcolor3](https://www.hjdskes.nl/projects/gcolor3/) for selecting on-screen colors.

## Notes

- Though there is a GUI for adjusting the time zone of the desktop clock, there is no GUI for changing the actual system time zone. If you need to change it, open a terminal and run `timedatectl set-timezone [Region/City]` (use tab-completion to see available options).
- There is no GUI for creating additional user accounts. For advice on how to add a new user via the terminal, please refer to [this ArchWiki article](https://wiki.archlinux.org/title/Users_and_groups#Example_adding_a_user).
