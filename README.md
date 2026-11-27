# BeaconMac

BeaconMac is a free macOS keyboard shortcut reference app from EyeTech Analytics, built for blind and low-vision Mac users. Press Control + Option + G in any app and a guide list opens with 82 shortcut guides, ready to read with VoiceOver or the keyboard.

**Current version: 1.0.1** (signed with Developer ID and notarized by Apple)

## Download

Download from this repository or from [eyetechanalytics.com](https://eyetechanalytics.com/projects/):

- [BeaconMac.dmg](https://github.com/eyetechanalytics/BeaconMac/raw/main/BeaconMac.dmg): open it, then drag BeaconMac to Applications, or run the installer inside it.
- [BeaconMac.pkg](https://github.com/eyetechanalytics/BeaconMac/raw/main/BeaconMac.pkg): the installer on its own. It puts BeaconMac in Applications and opens it.

Both are signed and notarized, so macOS opens them without a security warning.

## Requirements

- A Mac with Apple silicon (M1 or later)
- macOS 12 Monterey or later
- Accessibility permission, for the global hotkey. macOS asks the first time BeaconMac opens: choose Open System Settings and turn BeaconMac on.

If you are updating from 1.0.0, turn BeaconMac off and on again once in System Settings > Privacy & Security > Accessibility.

## What it does

- Opens a categorized list of 82 shortcut guides from any app, with the default hotkey Control + Option + G (you can change it).
- Selects the guide for the app you were using, when there is one.
- Searches the commands inside a guide (Command + F) and shows one category at a time (Command + Shift + F). VoiceOver announces how many commands match.
- Moves the same way everywhere: Up and Down Arrow move through headings, Left and Right Arrow through rows, Return opens a guide and Escape closes.
- Has a keyboard help window: press Question Mark.
- Uses native rows that VoiceOver reads clearly, and steps aside for VoiceOver's Application and Window Choosers (VO + F1, VO + F2).

Guides cover macOS and its built-in apps, Microsoft Office for Mac and Office 365 online, Google Workspace, Apple iWork, browsers, communication and developer tools, media and audio production apps, and VoiceOver, Voice Control, Dictation, Zoom, Flo Tools, PTAccess and Libby.

## What's new in 1.0.1

- Search inside a guide and filter by category.
- Signed with Developer ID and notarized by Apple.
- A new, original app icon.
- The Contact guide and About box list the EyeTech Analytics main office number.
- The update check and update alert point to the right download.

The full list is in CHANGELOG.md inside BeaconMac.zip.

## Source code

[BeaconMac.zip](https://github.com/eyetechanalytics/BeaconMac/raw/main/BeaconMac.zip) holds the full Swift source for this version, with build instructions in its README. Building needs Xcode Command Line Tools on a Mac with Apple silicon.

## Support

EyeTech Analytics  
Main office: (859) 357-2940  
beacon@eyetechanalytics.com  
https://eyetechanalytics.com/projects/

Shortcut corrections are welcome, especially ones tested in the app with VoiceOver.

## License

BeaconMac is distributed under the MIT License.
