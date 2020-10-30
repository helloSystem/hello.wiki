# Desktop components

## Filer

File manager that can handle (simplified) `.app` and `.AppDir` bundles

## Menu

Global menu bar that displays the System menu for system-wide commands (such as 'About this Computer'), and the active application's menus. It also contains a search box to search in the menus.

## Dock

A Dock that shows icons for running and pinned applications. (In the future it should als get an animated icon as a launching indicator for applications that are being launched but are not yet showing a window.)

# Specifications

## Appplication bundles

Whenever possible, `.app` or `.AppDir` bundles shall be used. XDG-style `.desktop` files are considered legacy.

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