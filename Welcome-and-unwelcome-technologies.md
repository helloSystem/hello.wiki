We are not building a "Linux distribution". In fact, we are building the opposite of a "Linux distribution". We are building minimalistic end-user appliances (embedded systems for the desktop, possibly for media consumption devices and other form factors) that happen to use a Linux kernel as its hardware abstraction layer, but otherwise has not much in common with a "Linux distribution".

In fact, we may even want to use another kernel such as FreeBSD. Which is not only a kernel but a complete operating system - big difference!

Some technologies are wanted in this project because they make life easy and elegant. 

* **Qt**: May not be perfect (C++!) but as long as GNUstep doesn't really leap forward into the present time, Qt is probably the most pragmatic cross-platform GUI toolkit available right now
* **mDNSResponder**: https://cmcenroe.me/2017/01/08/freebsd-macos-file-sharing.html

Some technologies are not wanted in this project because they are too complex or deemed aesthetically unpleasant. __This does NOT mean that they are generally "bad", they just are not a good match with the design intentions of this project.__

* **Touch**: The desktop system will be a workstation for productive work, and be entirely mouse-centric. Touch interfaces are for light media consumption, not for productive work
* **btrfs**: Has eaten my data once as my disk approached 100% fill level (as it always does)
* **Gnome**: While nicely designed on the surface, it is too complex technologically and seems to follow a design philosophy different from the original Macintosh desktop. KDE: Can do many things, but everything can (and needs to) be configured, while we want to keep configurability at the bare minimum. --> Use something much simpler instead, e.g., a tiny Qt-based desktop environment
* **Gtk:** Not really focused on cross-platform, code increasingly entangled with the Gnome ecosystem --> Use Qt instead
* **Wayland:** Under development since a long time, it offers no clear advantage over Xorg while it makes things more complicated (e.g, breaks screen recording) --> Use Xorg instead, or (maybe even better) no X server at all but pure framebuffer (like *ELEC does for media centers). Also see https://gist.github.com/probonopd/9feb7c20257af5dd915e3a9f2d1f2277
* **XDG Desktop spec:** Does not take into account the dynamic nature of applications being able to come and go on removable media, is clearly inferior to LaunchServices on the Mac --> Develop AppImage/appimaged into something that can match Mac System 1 and/or Mac LaunchServices functionality
* Fonts that are metrically compatible to, but make no attempt at being visually similar to, original typefaces. Especially: **Fonts designed by Ascender Corporation.** We have had to look at those subjectively unaesthetic surrogates for way to long. --> Use fonts visually similar to the original 35 PostScript fonts, and/or new original typeface designs not metrically compatible to anything
* **Package managers for end-user applications**: Those are aimed at "managing the system", whereas everything that is to be managed on our system can be managed in the file manager and/or other GUI elements. --> Use package managers to produce a system image, which is considered immutable for the end user (like on almost every embedded system/software appliance)
* **Configuration files, IP addresses**: The user should not have to configure anything. --> Use Zeroconf to find devices and services on the network throughout the whole system
* **D-Bus**: IPC, but complicated. Why do we need XML schema files, why is there sometimes `/` notation and sometimes `.`, and so on. IPC is a good thing, but this implementation is too complicated!
* **Security that restricts what the user or applications can do**: If you need this, this is not the system for you. Trying to build in "security" only makes the system much, much more complex, cumbersome, and less fun to use, while the benefit is questionable in many cases. --> Run as root the whole time; or, at the bare minimum, have root-equal rights for the user