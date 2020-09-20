# Welcome to the hello wiki!

[![](https://cdn.dribbble.com/users/2735/screenshots/119648/shot_1298549023.png)](https://dribbble.com/shots/119648-Hello-Mac-)

This repository is currently just a placeholder for this wiki, where ideas are collected on hello. Partly inspired by my [six-part series about #LinuxUsability](https://medium.com/@probonopd/make-it-simple-linux-desktop-usability-part-1-5fa0fb369b42).

## Objectives

* Build a modern, elegant desktop operating system that conceptually matches the simplicity of Macintosh System 1
* Binary compatibility (newer apps always must run on older versions of the OS)
* Visual elegance matching the conceptual elegance (check out the work of people like https://alexanderustinov.tumblr.com/... let's collect some more here)
* Lots of polish
* Dedicated to personal computer desktops with as little complications as possible (no server stuff, no mobile stuff)
* Be able to run the ["Libre Graphics Suite"](https://github.com/AppImage/AppImageKit/wiki/Libre-Graphics-Suite)
* Be able to run on inexpensive devices (e.g., ARM-based embedded systems)

## Must read

* https://www.folklore.org/
* Oral History of Andy Hertzfeld and Bill Atkinson, https://archive.computerhistory.org/resources/access/text/2013/05/102658007-05-01-acc.pdf
* Learn from Mac OS X how to suck less at system integration https://github.com/AppImage/appimaged/issues/30
* My six-part series about #LinuxUsability https://medium.com/@probonopd/make-it-simple-linux-desktop-usability-part-1-5fa0fb369b42
* History of GNOME and Eazel https://en.wikipedia.org/wiki/Eazel
* Launch Services https://developer.apple.com/documentation/coreservices/launch_services

## Must watch

* Poma Ads: Apple Macintosh "Hello 1" (1984) https://www.youtube.com/watch?v=YaFTLrULHwg
* Apple WWDC 2000 Session 144 - Mac OS X: Application Packaging and Document Typing https://www.youtube.com/watch?v=qQsnqWJ8D2c
* Apple WWDC 2001 Session 114 - Application Packaging and Document Binding https://www.youtube.com/watch?v=e7TOAsL-CPY
* 2018 Desktop Linux Platform Issues https://media.ccc.de/v/ASG2018-174-2018_desktop_linux_platform_issues#

## Design principles

* Simplicity wins
* Make it no more complicated than Macintosh System 1
* https://github.com/AppImage/AppImageKit/wiki/Design-principles
* The system = one file
* Each application = one file

## Technology

* FreeBSD based (not Debian or Ubuntu because the "Linux Desktop" is a mess beyond repair)
* Or [Haiku](https://www.haiku-os.org/)? Is Haiku actually "hello" done consequently (whole stack)?
* The operating system is contained inside a single read-only image that the user cannot mess with (think of it as the "System" file in Macintosh System 1). This is booted using SystemImageKit
* AppImages are used for the applications
* A custom or customized desktop environment is used that uses concepts (not: copies the look and feel of) Macintosh System 1 and Mac OS X around 10.4, e.g., global menus, application bundles, no launcher, no applications menu, no app store, just drag-and-drop in the file manager
* (At least) the ABI guarantees and lifecycle of RHEL/CentOS

## What to do

* Stand on the shoulders of giants
* Change the world

## What NOT to do

* Build yet another "Linux distribution" with a Mac theme on an existing desktop environment

> "As a Mac user that went FOSS I can say, I am tired of the other DEs putting liptstick on the pig. All the changes are just superficial. - @dszidi"

## Visual Design

* Screen is a [rounded rect](https://www.folklore.org/StoryView.py?story=Round_Rects_Are_Everywhere.txt), https://manytricks.com/displaperture/displaperture.png
* Use animations to make easy to understand what is going on (not as a mere "bling" factor) https://uxdesign.cc/my-attempt-at-redesigning-the-desktop-experience-macos-case-study-99f5f2fb3b10

## Prior Art

### Other systems

#### Classic MacOS

In the original 1984 Macintosh desktop, every application was a single file that could be freely moved around in the file system. No installation was necessary. The system used a desktop database that automatically associated files with the applications that had created them (using the type and creator resrouces).  The desktop information was stored in two files, `Desktop DB` and `Desktop DF`).

![apple_macintosh_desktop](https://user-images.githubusercontent.com/2480569/48966839-08857480-efd0-11e8-9eba-48da3dcd625c.png)

Source: Wikipedia

Note that when after the merger with NeXT, Apple went on to create Mac OS X, they explicitly stated in 2000 (16 years after Classic Mac OS) that it was their objective to match that level of simplicity for modern applications.

![screenshot_2018-11-24_11-04-27](https://user-images.githubusercontent.com/2480569/48966871-6d40cf00-efd0-11e8-93aa-6fdea6c46759.png)

(Source: [Apple WWDC 2000 Session 144](https://www.youtube.com/watch?v=qQsnqWJ8D2c) - Mac OS X: Application Packaging and Document Typing, 3:22)

#### NeXTStep, NeXTSTEP, OPENSTEP

NeXTSTEP was an operating system launched by Steve Jobs' NeXT Computer in the late 1980s and is the predecessor to today's macOS. It had a concise concept application system integration. Let's the system describe itself:

![next1](https://user-images.githubusercontent.com/2480569/48966709-dcb5bf00-efce-11e8-990e-c2d0e09e74d6.png)

Source: https://medium.com/@probonopd/make-it-simple-linux-desktop-usability-part-6-1c03de7c00a9

This is how NeXT Workspace Manager (in 1989) automatically handled file associations using the Apps directory. Note that no files (other than the application itself) have to be copied around, no databases have to be manually triggered.

The applications themselves were directories that the file manager showed like files, but the terminal showed like directories:

![filesys](https://user-images.githubusercontent.com/2480569/48966751-5baaf780-efcf-11e8-830a-288ebe52a772.png)

Source: https://medium.com/@probonopd/make-it-simple-linux-desktop-usability-part-6-1c03de7c00a9

NeXTSTEP 1.0 filesystem in Terminal vs. Directory Browser GUI

#### Mac OS X

When Mac OS X was created around 2000, Application Packaging and Document Typing merged the simplicity of Classic Mac OS single-file applications with the benefits of NeXT-style application directories, and introduced a new bundle format and Launch Services. This is explained in detail in

* Apple WWDC 2000 Session 144 - Mac OS X: Application Packaging and Document Typing https://www.youtube.com/watch?v=qQsnqWJ8D2c
* Apple WWDC 2001 Session 114 - Application Packaging and Document Binding https://www.youtube.com/watch?v=e7TOAsL-CPY

#### BeOS

* https://en.wikipedia.org/wiki/BeOS

## What needs to be built

* __hello Desktop__: What draws the global menu bar, windows etc. ("desktop environment" including "window manager" in Linux terminology?)
* __hello Filer__: File manager (Finder replacement, "Filer"?), e.g., based on https://github.com/rodlie/qtfm (Qt) or http://ignorantguru.github.io/spacefm/ (Gtk) with support for AppDir and AppImage and SystemImageKit so that you can manage the system and the apps by drag-and-drop in the file manager ("File manager" in Linux terminology). Beginnings of a prototype: https://github.com/probonopd/filer/
* __hello Launch Services__: The equivalent of https://developer.apple.com/documentation/coreservices/launch_services (has no Linux equivalent as of yet?)
* __hello System__: Live ISO image containing the above components, e.g., based on CentOS (known for its ABI stability guarantees)

## Branding

* Some variation of a handwritten "hello" that fits into the series of existing ones but does not 1:1 copy them. The original one from 1984 had a loop in the "h" and a dot at the end and looks a bit quirky, as if it was really drawn with the mouse. The iMac one had no loop and no dot and is much more slick, as if it was drawn with a tablet. Original Mac icon designer Susan D. Kare is [selling](https://kareprints.com/hello-on-blue/) a pixelated version from 2012 with no loop but a dot