### `formatBytes` and `formatMegaBytes`

Formats byte values as readable & localized file sizes

```swift
Text(formatBytes(1536))
Text(formatMegaBytes(512))
```

### `ConvertibleToByteCount`

Protocol used by `formatBytes` and `formatMegaBytes`

```swift
let bytes = 1536.toByteCount()
```

### `formatISO`

Converts ISO input into a display string and formats dates as ISO strings

```swift
Text(formatISO("2025-01-14T09:41:00+0000"))
let iso = formatISO(Date())
```

### `timeSinceISO`

Builds localized relative time text from an ISO string or date

```swift
Text(timeSinceISO("2025-01-14T09:41:00+0000"))
Text(timeSinceISO(Date()))
```

### `timeFromDate`

Formats a date as `HH:mm`

```swift
Text(timeFromDate(Date()))
```

### `prettyJSON`

Pretty-prints JSON input when possible

```swift
let pretty = prettyJSON("{\"name\":\"Screch\"}")
```

### `getMimeType`

Returns the MIME type for a file URL extension

```swift
let type = getMimeType(URL(fileURLWithPath: "/tmp/avatar.png"))
```

### `applyPercentEncoding`

Percent-encodes a string for URL path usage

```swift
let encoded = "hello world".applyPercentEncoding()
```

### `FormatStyle` helpers

Adds percent and fraction formatting shortcuts

```swift
Text(0.845, format: .percentRounded(1))
Text(12.345, format: .fractionDigits(2))
```