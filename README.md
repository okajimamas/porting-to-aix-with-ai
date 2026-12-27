# Modern browsers on AIX, and more

Firefox, Chromium, LibreOffice, OpenCode and others, running on IBM AIX 7.3.
Claude Code wrote the porting changes, except where noted. Published
ports are linked below.

## Why this exists

I like AIX, and it made me sad that there is not a single supported
web browser for it. So I decided to see modern software running on
AIX, using AI.

This is an experimental project, not a polished or production-ready
port, and it has only been tested lightly. If you use AIX, I hope it
saves you some time.

## Ports

| Port | Original project | Port repo | Current status on AIX |
| --- | --- | --- | --- |
| Firefox | [Mozilla](https://www.mozilla.org/firefox) | [patches-for-webbrowser-on-aix/firefox](https://github.com/okajimamas/patches-for-webbrowser-on-aix/tree/main/firefox) | Version 153 ESR opens everyday web sites, with a JavaScript JIT and WebGL 2. The usual sandbox is not available. No sound, H.264 or WebRTC. |
| Chromium | [Chromium](https://www.chromium.org/Home) | [patches-for-webbrowser-on-aix/chromium](https://github.com/okajimamas/patches-for-webbrowser-on-aix/tree/main/chromium) | Version 146 runs with tabs, bookmarks and history. No process sandbox and no sound. |
| LibreOffice | [LibreOffice](https://www.libreoffice.org/) | [patches-for-libreoffice-on-aix](https://github.com/okajimamas/patches-for-libreoffice-on-aix) | Calc, Writer, Impress, Draw and Math open, edit and save files. Base starts but cannot create a database. |
| Mozc | [google/mozc](https://github.com/google/mozc) | [patches-for-mozc-on-aix](https://github.com/okajimamas/patches-for-mozc-on-aix) | Japanese input works in Firefox and a small GTK 3 test program. |
| GTK 3 | [GTK](https://gtk.org/) | [patches-for-gtk3-on-aix](https://github.com/okajimamas/patches-for-gtk3-on-aix) | Test programs show windows, text, icons and the file chooser. |
| Xfce | [Xfce](https://www.xfce.org/) | [patches-for-xfce-on-aix](https://github.com/okajimamas/patches-for-xfce-on-aix) | The desktop starts, runs programs from its menus and logs out. It does not notice file changes by itself. |
| Xfce Terminal | [Xfce](https://docs.xfce.org/apps/xfce4-terminal/start) | [patches-for-xfce-on-aix](https://github.com/okajimamas/patches-for-xfce-on-aix) | Opens a shell. |
| Mousepad | [Xfce](https://docs.xfce.org/apps/mousepad/start) | [patches-for-xfce-on-aix](https://github.com/okajimamas/patches-for-xfce-on-aix) | Edits text files. |
| PCManFM | [lxde/pcmanfm](https://github.com/lxde/pcmanfm) | [patches-for-pcmanfm-on-aix](https://github.com/okajimamas/patches-for-pcmanfm-on-aix) | Copies, moves, searches, renames and deletes files. Folders do not refresh by themselves. |
| eww | [elkowar/eww](https://github.com/elkowar/eww) | [patches-for-eww-on-aix](https://github.com/okajimamas/patches-for-eww-on-aix) | Shows CPU, memory, disk and network widgets on X11. No Wayland, temperature or battery values. |
| btop | [aristocratos/btop](https://github.com/aristocratos/btop), ported to AIX by [Martin Lonkwitz](https://github.com/mawelo/aix-btop) | [patches-for-btop-on-aix](https://github.com/okajimamas/patches-for-btop-on-aix) | This project only adds a core map for many threads per core. Runs on POWER10 and POWER11. No temperature, battery or GPU values. |
| OpenCode | [anomalyco/opencode](https://github.com/anomalyco/opencode) | [patches-for-opencode-on-aix](https://github.com/okajimamas/patches-for-opencode-on-aix) | The terminal UI, file edits and shell commands work with a local model. |
| llama.cpp | [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | [patches-for-llama-cpp-on-aix](https://github.com/okajimamas/patches-for-llama-cpp-on-aix) | Chat with Qwen4 35B-A3B and `llama-server` work on POWER11, with MMA acceleration. No web UI. |
| stable-diffusion.cpp | [leejet/stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) | [patches-for-stable-diffusion-cpp-on-aix](https://github.com/okajimamas/patches-for-stable-diffusion-cpp-on-aix) | Generates 512×512 images with FLUX.2 klein 4B, entirely on AIX. |
| QEMU | [QEMU](https://www.qemu.org/) | [patches-for-qemu-on-aix](https://github.com/okajimamas/patches-for-qemu-on-aix) | Runs x86_64 guests such as Debian 13, Alpine Linux and Haiku by software emulation. No sound. |
| Chocolate Doom | [chocolate-doom/chocolate-doom](https://github.com/chocolate-doom/chocolate-doom) | [patches-for-chocolate-doom-on-aix](https://github.com/okajimamas/patches-for-chocolate-doom-on-aix) | Runs in a window on Xfce with the [Freedoom](https://github.com/freedoom/freedoom) data. Moving, shooting, saving and loading work on a virtual display. No sound. Only the SDL2 library needed changes. |

## Credits

The software itself is the work of the original authors and
contributors, and these ports would not exist without them. The AIX
port of btop is by Martin Lonkwitz. Some other ports, such as Firefox and
Chromium, also build on patches by others, who are named in their
repositories. The other changes needed for AIX were written by Claude
Code, directed by okajimamas.

This is an unofficial personal project. It is not affiliated with or
endorsed by IBM, Anthropic or any of the original projects. Please do
not report problems with these ports to the original authors. For a
published port, use the repository linked above instead.
