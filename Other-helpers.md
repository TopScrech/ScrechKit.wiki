## Platform helpers

### `Pasteboard.copy`

Copies text or URLs to the system pasteboard

```swift
Pasteboard.copy("Copied")
Pasteboard.copy(URL(string: "https://screch.app"))
```

### `Bundle.version` and `Bundle.build`

Reads version and build from the main bundle

```swift
let version = Bundle.version
let build = Bundle.build
```

### `Color`

Adds a hex initializer and raw representable support for storage

```swift
let color = Color(0x00AEEF)
```

### `UniversalImage`

Typealias for `NSImage` on macOS and `UIImage` elsewhere

```swift
let image: UniversalImage
```

### `openSettings`

Opens your app settings page

```swift
openSettings()
```

### `openHealthApp`

Opens Apple Health on iOS

```swift
openHealthApp()
```

### `openInFinder` and `openInFinderOrCreate`

Opens an existing path in Finder or creates a folder before opening it

```swift
openInFinder(rootedAt: folderPath)
openInFinderOrCreate(folderPath)
```

### `grantAchievement`

Reports a Game Center achievement, works only in release builds

```swift
grantAchievement("finished_first_workout")
```

### `UNNotificationSound`

Adds convenience helpers for critical notification sounds and ringtone sounds where available

```swift
let sound = UNNotificationSound.critical("alert.caf", volume: 0.8)
```

### `ButtonRole.confirmy`

Uses `.confirm` on newer OS versions and `nil` elsewhere

```swift
Button("Continue", role: .confirmy) {
    continueAction()
}
```

### `delay` and `main`

Legacy convenience helpers for delayed and main-thread execution

```swift
delay {
    refresh()
}

main {
    updateUI()
}
```