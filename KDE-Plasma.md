[KDE Plasma](https://kde.org/plasma-desktop/) is an extremely popular and feature-rich desktop environment. It's more familiar, customizable, and light on resources than GNOME, more versatile than Cinnamon, and more modern than Xfce. Highly recommended for most users!

[![Screenshot of GDL's KDE Plasma environment](images/gdl-kde-plasma-small.jpg)](images/gdl-kde-plasma.jpg)

## Customizations

- Red-and-black theme ([Matchama Dark Aliz](https://gitlab.com/cscs/matchama-kde)) paired with neon icons ([BeautyLine](https://store.kde.org/p/1425426/)) and a golden cursor ([Breeze Amber](https://kver.wordpress.com/2015/01/09/curses-i-mean-cursors/)).
- Keyboard shortcuts (note that <kbd>Super</kbd> is called <kbd>Meta</kbd> in KDE settings):

Shortcut | Effect
--- | ---
<kbd>Super</kbd>+<kbd>↑</kbd> | Maximize window.
<kbd>Super</kbd>+<kbd>↓</kbd> | Minimize window.
<kbd>Super</kbd>+<kbd>←</kbd>/<kbd>→</kbd> | Tile window to the left/right (<kbd>Super</kbd> can also be used with numpad keys for tiling to the corners and top/bottom of the screen).
<kbd>Shift</kbd>+<kbd>🔆⇧</kbd>/<kbd>🔅⇩</kbd> | Increase/decrease window opacity (alternatively, scroll the mouse wheel on the window's title bar).
<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>↑</kbd>/<kbd>↓</kbd>/<kbd>←</kbd>/<kbd>→</kbd><br>or<br><kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>↑</kbd>/<kbd>↓</kbd>/<kbd>←</kbd>/<kbd>→</kbd> | Move one workspace (virtual desktop) up/down/left/right.
<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>↑</kbd>/<kbd>↓</kbd>/<kbd>←</kbd>/<kbd>→</kbd><br>or<br><kbd>Super</kbd>+<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>↑</kbd>/<kbd>↓</kbd>/<kbd>←</kbd>/<kbd>→</kbd> | Move window one workspace (virtual desktop) up/down/left/right.
<kbd>Super</kbd>+<kbd>B</kbd> | Hide/show window **b**orders.
<kbd>Super</kbd>+<kbd>D</kbd> | Show **d**esktop.
<kbd>Super</kbd>+<kbd>W</kbd> | Launch default **w**eb browser.
<kbd>Super</kbd>+<kbd>C</kbd> | Launch **c**alculator (`kcalc`).
<kbd>Super</kbd>+<kbd>T</kbd> | Launch default **t**erminal (`konsole`).
<kbd>Shift</kbd>+<kbd>Super</kbd>+<kbd>T</kbd> | Launch a fun alternative **t**erminal ([`cool-retro-term`](https://github.com/Swordfish90/cool-retro-term)).
<kbd>Super</kbd>+<kbd>E</kbd> | Launch text **e**ditor (`kate`).
<kbd>Shift</kbd>+<kbd>Super</kbd>+<kbd>E</kbd> | Launch **e**moji selector.
<kbd>Super</kbd>+<kbd>F</kbd> | Launch **f**ile manager (`dolphin`).
<kbd>Super</kbd>+<kbd>S</kbd> | Launch **s**ettings manager.
<kbd>Super</kbd>+<kbd>K</kbd> | **K**ill selected window (`xkill`).
<kbd>Super</kbd>+<kbd>L</kbd> | **L**ock screen.

- Two keyboard shortcuts have also been added to the terminal emulator [Konsole](https://konsole.kde.org/) to assist those accustomed to [Terminator](https://wiki.archlinux.org/title/Terminator):

Shortcut | Effect
--- | ---
<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd> | Split the terminal vertically.
<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> | Split the terminal horizontally.

- Finally, the behavior of highlighting text by holding <kbd>Shift</kbd> while using numpad keys is adjusted to suit most modern users' expectations.

## Software

In addition to the [default GDL software](https://github.com/GoldenDrakeStudios/golden-drake-linux#software), the following packages are installed:

- Several standard KDE apps, including:
  - [KDE Connect](https://kdeconnect.kde.org/) for seamlessly connecting your PC and smartphone.
  - [Okular](https://apps.kde.org/okular/) for viewing PDFs, comic books, and various other documents.
  - [Gwenview](https://apps.kde.org/gwenview/) for viewing images.
  - [Kamoso](https://apps.kde.org/kamoso/) for taking webcam pictures/video with various filters.
  - [Discover](https://apps.kde.org/discover/) for managing updates and searching for new (non-AUR) apps to install.
- A handful of casual [KDE games](https://apps.kde.org/categories/games/):
  - [KBlocks](https://apps.kde.org/kblocks/) (Tetris clone)
  - [KBreakout](https://games.kde.org/games/kbreakout/)
  - [KMines](https://apps.kde.org/kmines/)
  - [Kolf](https://apps.kde.org/kolf/)
  - [KReversi](https://games.kde.org/kreversi/)
  - [KsirK](https://games.kde.org/games/ksirk/) (Risk clone)
  - [KSudoku](https://games.kde.org/games/ksudoku/)

## Notes

If a game exhibits screen-tearing or other issues that might be caused by the window compositor, disable/enable compositing via <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>F12</kbd>.
