Nova Launcher


# GO TO RELEASES FOR NEW VERSIONS!!!

A desktop launcher for your Steam library on Linux and Windows, written in Rust with egui.

Features
Browse and search your installed Steam games
Filter by All, Backlog, Co-op or Finished, and sort biggest first
Recently played and "Pick for me"
Sale watch
Notes and news
Chat and downloads panels
Install from a store link or App ID
Optional minimize on play, and a seasonal theme
Install

You need Steam installed. Download the build for your system from the Releases page.

Linux

Requires x86-64 and glibc 2.39 or newer.

bash
tar -xzf nova-launcher-linux.tar.gz
./nova-launcher
Windows

Unzip everything, keep WebView2Loader.dll next to nova-launcher.exe, then run the exe.

Troubleshooting
No games found: set the STEAM_DIR environment variable to your Steam folder, then press Refresh.
Window won't open on Wayland: try env -u WAYLAND_DISPLAY ./nova-launcher.
