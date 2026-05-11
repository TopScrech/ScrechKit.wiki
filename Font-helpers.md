### Dynamic type shortcuts

Applies SwiftUI text styles with short modifiers

```swift
Text("Large title").largeTitle()
Text("Title").title()
Text("Title 2").title2()
Text("Title 3").title3()
Text("Headline").headline()
Text("Callout").callout()
Text("Subheadline").subheadline()
Text("Footnote").footnote()
Text("Caption").caption()
Text("Caption 2").caption2()
```

> replaces `.font(font)`

### Weighted and designed fonts

Applies text styles with weight and design

```swift
Text("Dashboard")
    .title(.semibold, design: .rounded)
```

### Font design and weight helpers

Short helpers for common font design and weight changes

```swift
Text("Serif").serif()
Text("Rounded").rounded()
Text("Regular").unbold()
Text("Emphasis").semibold()
```

### `fontSize`

Applies a fixed system font size

```swift
Text("Fixed")
    .fontSize(14)
```

### `tightening`

Enables or disables text tightening

```swift
Text("Long title")
    .tightening(true)
```

## View elements

### `SFButton`

Creates a simple SF Symbol button

```swift
SFButton("gearshape") {
    openSettings()
}
```

### `ListButton`

Creates a list row styled as an action button

```swift
ListButton("Manage", icon: "slider.horizontal.3", actionIcon: "chevron.right") {
    openSettings()
}
```

### `ListLink`

Creates a list row navigation link

```swift
ListLink("Profile", icon: "person.crop.circle") {
    ProfileView()
}
```

### `PulseCircle`

Shows an animated pulsing status dot

```swift
PulseCircle(.green, size: 10)
```

### `ConfigureWidgetView`

Shows a compact helper view that explains how to configure a widget

```swift
ConfigureWidgetView(
    "Configure",
    image: Image(systemName: "hammer"),
    lastStep: "**Choose a server** from the list"
)
```

### `LabeledContent`

Adds a convenience initializer with a system image label and text value

```swift
LabeledContent("Status", icon: "checkmark.circle", value: "Ready")
```

### `Text`

Adds a numeric initializer for `Text`

```swift
Text(42)
```

### `imagePicker`

Presents the photo library and returns a selected image

```swift
Button("Pick Image") {
    showImagePicker = true
}
.imagePicker($showImagePicker, image: $selectedImage)
```

### `cameraPicker`

Presents the camera and returns the captured image

```swift
Button("Take Photo") {
    showCamera = true
}
.cameraPicker($showCamera, image: $capturedImage)
```