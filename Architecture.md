# Desktop components

## Filer

File manager that can handle (simplified) `.app` and `.AppDir` bundles

## Menu

Global menu bar that displays the System menu for system-wide commands (such as 'About this Computer'), and the active application's menus. It also contains a search box to search in the menus.

## Dock

A Dock that shows icons for running and pinned applications. (In the future it should als get an animated icon as a launching indicator for applications that are being launched but are not yet showing a window.)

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

## `launch` command

The `launch` command is used to launch applications without specifying a path to them. The `launch` command is expceted to determine the preferred instance of an application with the given name. (The `launch` command is supposed to find the _preferred_ instance, e.g., the one with the highest version, the one last put onto the system, etc.) Eventually the `launch` command should also get knowledge which application to open a file with.