[GNOME](https://www.gnome.org/) is an extraordinarily modern, clean, and elegant desktop environment (DE). It doesn't offer as many customization options as other DEs, but the unique experience it provides is sleek, well-designed, and efficient.

## Customizations

- Red-and-black theme ([Matcha Dark Aliz](https://github.com/vinceliuice/Matcha-gtk-theme)) paired with golden icons ([Surfn Numix](https://github.com/erikdubois/Surfn)) and a golden cursor ([Breeze Amber](https://kver.wordpress.com/2015/01/09/curses-i-mean-cursors/)).
- Keyboard shortcuts:
  - **Super+D**: Show desktop.
  - **Super+W**: Launch default **w**eb browser.
  - **Super+T**: Launch default **t**erminal.
  - **Shift+Super+T**: Launch a fun alternative **t**erminal ([`cool-retro-term`](https://github.com/Swordfish90/cool-retro-term)).
  - **Super+C**: Launch **c**alculator (`gnome-calculator`).
  - **Shift+Super+C**: Launch GNOME **c**haracter map to access emojis and other special characters (`gnome-characters`).
  - **Super+E**: Launch text **e**ditor (`gedit`).
  - **Super+F**: Launch **f**ile manager (`nautilus`).
  - **Super+S**: Launch **s**ettings manager.
  - **Super+L**: **L**ock screen.
- The default terminal emulator is set to [`terminator`](https://wiki.archlinux.org/title/Terminator) to take advantage of its ability to split the terminal vertically (**Ctrl+Shift+E**) and horizontally (**Ctrl+Shift+O**). The [GNOME terminal](https://gitlab.gnome.org/GNOME/gnome-terminal) is still available as a backup and, of course, you can easily install your own favorite terminal.
- Finally, the behavior of highlighting text by holding the Shift key while using numpad keys is adjusted to suit most modern users' expectations.

## Software

In addition to the [default GDL software](https://github.com/GoldenDrakeStudios/golden-drake-linux#software), the following packages are installed:

- The [`gnome`](https://archlinux.org/groups/x86_64/gnome/) group, including:
  - [GNOME Software](https://gitlab.gnome.org/GNOME/gnome-software) for managing updates and discovering new (non-AUR) apps to install
  - [Cheese](https://wiki.gnome.org/Apps/Cheese) for taking webcam pictures/video with various filters
- The [`gnome-extra`](https://archlinux.org/groups/x86_64/gnome-extra/) group, including:
  - [Evolution](https://wiki.gnome.org/Apps/Evolution) for integrated mail/calendar/contacts functionality
  - Several casual GNOME games, including:
    - [Mines](https://wiki.gnome.org/Apps/Mines)
    - [Nibbles](https://wiki.gnome.org/Apps/Nibbles)
    - [Sudoku](https://wiki.gnome.org/Apps/Sudoku)
    - [Iagno](https://wiki.gnome.org/action/show/Apps/Reversi) (Reversi/Othello)
    - [Quadrapassel](https://wiki.gnome.org/Apps/Quadrapassel) (Tetris clone)
- [Variety](https://peterlevi.com/variety/) for wallpaper slideshow functionality.
- [Gcolor3](https://www.hjdskes.nl/projects/gcolor3/) for selecting on-screen colors.
- [Drawing](https://maoschanz.github.io/drawing/) for simple graphical tasks (and [MacPaint](https://en.wikipedia.org/wiki/MacPaint) nostalgia).
- [Audacious](https://audacious-media-player.org/) for music and [GNOME Videos](https://wiki.gnome.org/Apps/Videos) (a.k.a., Totem) for videos. [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) and [PipeWire](https://pipewire.org/) are installed along with all the [GStreamer](https://gstreamer.freedesktop.org/) multimedia plugins plus a soundfont for [MIDI](https://wiki.archlinux.org/title/MIDI) files.
- The [Transmission](https://transmissionbt.com/) BitTorrent client (GTK+ version).

## Notes

- Some settings aren't available in GNOME's primary settings menu, but can be accessed through GNOME Tweaks or GNOME Extensions.