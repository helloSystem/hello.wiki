# Desktop components

## Filer

File manager that can handle (simplified) `.app` and `.AppDir` bundles

## Menu

Global menu bar that displays the System menu for system-wide commands (such as 'About this Computer'), and the active application's menus. It also contains a search box to search in the menus.

## Dock

A Dock that shows icons for running and pinned applications. (In the future it should als get an animated icon as a launching indicator for applications that are being launched but are not yet showing a window.)

## `launch` command

The `launch` command is used to launch applications without specifying a path to them.

The `launch` command is expceted to determine the preferred instance of an application with the given name. (The `launch` command is supposed to find the _preferred_ instance, e.g., the one with the highest version, the one last put onto the system, etc.) Eventually the `launch` command should also get knowledge which application to open a file with.

Filer is supposed to launch all applications through the `launch` command. Shell scripts, `.desktop` files, etc. should be written to use the `launch` command rather than hardcoding paths to applications, where appropriate.

If an application cannot be launched, the `launch` command shall give a localized, understandable clear-text error message and offer a solution if possible; fall back to the console output of the application that could not be launched.
When beginning to launch an application, the `launch` command shall notify the Dock via some IPC mechanism (ideally something _much_ simpler than the convoluted D-Bus) about the icon and name of the application about to be launched, so that the Dock can start a launch animation until the application is showing its first window).

# Specifications

## Appplication bundles

Whenever possible, `.app` or `.AppDir` bundles shall be used. XDG-style `.desktop` files are considered legacy and should be avoided.

### Simplified ROX-style `.app` bundles

Minimal requirements:

```
./Application.app
./Application.app/Application <-- (link to) the executable to be launched when Application.app is double clicked
./Application.app/Resources/Application.png <-- the application icon (png format)
```

For proper functionality, additional metadata may be required (such as localized application name, version, supported file formats, etc.)
### Simplified GNUstep-style `.AppDir` bundles

Minimal requirements:

```
./Application.AppDir
./Application.AppDir/AppRun <-- (link to) the executable to be launched when Application.app is double clicked
./Application.AppDir/.DirIcon <-- the application icon (png format)
```

For proper functionality, additional metadata may be required (such as localized application name, version, supported file formats, etc.)