Untested alpha builds of the Live ISO are available at https://github.com/helloSystem/ISO/releases/tag/continuous-hello.

![image](https://user-images.githubusercontent.com/2480569/95922776-4e11dd00-0db4-11eb-9457-8b78e5960a91.png)

# What works

* Automatic Raspberry Pi keyboard language detection, sets computer language, keyboard layout, and timezone
* Global menu for Qt5, KDE, Gtk 3 applications
* Filer file manager with initial `.app` and `.AppDir` support
* Filer window closes when medium is unmounted/removed
* Desktop icons
* Automount

# What does not work yet

Any help appreciated.

* Global menu for Firefox and Chrome
* Action Search in global menu
* gvfs, e.g., `computer:///` and `network://`
* Setting sound in global menu
* Unification of "Computer" menu and application menus
* Contents of `computer:///` on the desktop
* Unmount from the file manager: Operation not permitted
* `ksnip` screenshot tool crashes

# What does not look correct yet

* Qt5 style
* All UI fonts are ~2 pixels too high; can one adjust the baseline globally?

# What is not optimized yet

* Space. Way to many Kf5 dependencies are currently shipped due to `gmenudbusmenuproxy`