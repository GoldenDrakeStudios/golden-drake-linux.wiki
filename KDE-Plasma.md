[KDE Plasma](https://kde.org/plasma-desktop/) is an extremely popular and feature-rich desktop environment. It's more familiar, customizable, and light on resources than GNOME, more versatile than Cinnamon, more modern than Xfce, and (naturally) integrates well with various fantastic KDE apps such as [Kdenlive](https://apps.kde.org/kdenlive/), an advanced video editor, and [KDE Connect](https://kdeconnect.kde.org/), which seamlessly connects your computer and smartphone. Highly recommended for most users!

## Customizations

- Red-and-black theme ([Matchama Dark Aliz](https://gitlab.com/cscs/matchama-kde)) paired with neon icons ([BeautyLine](https://store.kde.org/p/1425426/)) and a golden cursor ([Breeze Amber](https://kver.wordpress.com/2015/01/09/curses-i-mean-cursors/)).
- Keyboard shortcuts (note that the "Super" key is called "Meta" in KDE settings):
  - **Super+Up**: Maximize window.
  - **Super+Down**: Minimize window.
  - **Super+Right/Left**: Tile window to the right/left (**Super** can also be used with **numpad keys** for tiling to the corners and top/bottom of the screen).
  - **Ctrl+Alt+Shift+Down/Up**: Decrease/increase window opacity (alternatively, scroll the **mouse wheel** on the window's title bar).
  - **Ctrl+Alt+Up/Down/Left/Right** or **Super+Ctrl+Up/Down/Left/Right**: Move one workspace (virtual desktop) up/down/left/right.
  - **Ctrl+Alt+Shift+Up/Down/Left/Right** or **Super+Ctrl+Shift+Up/Down/Left/Right**: Move window one workspace (virtual desktop) up/down/left/right.
  - **Super+B**: Hide/show window **b**orders.
  - **Super+D**: Show desktop.
  - **Super+W**: Launch default **w**eb browser.
  - **Super+C**: Launch **c**alculator (`kcalc`).
  - **Super+T**: Launch default **t**erminal (`konsole`).
  - **Shift+Super+T**: Launch a fun alternative **t**erminal ([`cool-retro-term`](https://github.com/Swordfish90/cool-retro-term)).
  - **Super+E**: Launch text **e**ditor (`kate`).
  - **Shift+Super+E**: Launch **e**moji selector.
  - **Super+F**: Launch **f**ile manager (`dolphin`).
  - **Super+S**: Launch **s**ettings manager.
  - **Super+K**: **K**ill selected window (`xkill`).
  - **Super+L**: **L**ock screen.
- Two keyboard shortcuts have also been added to the terminal emulator [Konsole](https://konsole.kde.org/) to assist those accustomed to [`terminator`](https://wiki.archlinux.org/title/Terminator):
  - **Ctrl+Shift+E**: Split the terminal vertically.
  - **Ctrl+Shift+O**: Split the terminal horizontally.
- Finally, the behavior of highlighting text by holding the **Shift** key while using **numpad keys** is adjusted to suit most modern users' expectations.

## Software

In addition to the [default GDL software](https://github.com/GoldenDrakeStudios/golden-drake-linux#software) and some standard KDE apps ([Dolphin](https://apps.kde.org/dolphin/), [Kate](https://apps.kde.org/kate/), [Okular](https://apps.kde.org/okular/), etc.), the following packages are installed:

- A few casual [KDE games](https://apps.kde.org/categories/games/):
  - [KBlocks](https://apps.kde.org/kblocks/) (Tetris clone)
  - [KBreakout](https://games.kde.org/games/kbreakout/)
  - [KMines](https://apps.kde.org/kmines/)
  - [Kolf](https://apps.kde.org/kolf/)
  - [KReversi](https://games.kde.org/kreversi/)
  - [KsirK](https://games.kde.org/games/ksirk/) (Risk clone)
  - [KSudoku](https://games.kde.org/games/ksudoku/)
- [Audacious](https://audacious-media-player.org/) for music and [VLC](https://www.videolan.org/vlc/) for videos. [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) and [PipeWire](https://pipewire.org/) are installed along with a soundfont for [MIDI](https://wiki.archlinux.org/title/MIDI) files.
- [Kamoso](https://apps.kde.org/kamoso/) for taking webcam pictures/video with various filters.
- The [Transmission](https://transmissionbt.com/) BitTorrent client (Qt version).

## Notes

If a game exhibits screen-tearing or other issues that might be caused by the window compositor, disable/enable compositing via **Alt+Shift+F12**.