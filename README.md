#  BackGlass
Backport for Liquid Glass by providing Alternatives for it on iOS 15+

## Usage
### .backportGlassEffect(_:, in:)
.backportGlassEffect works just like SwiftUI's native Glass Effect Modifier

#### Basic Example:
```swift
// Original
Text("Hello")
    .padding()
    .glassEffect(.regular)
// Backport
Text("Hello")
    .padding()
    .backportGlassEffect(.regular)
```

#### Advanced Example:
```swift
// Original
Text("Hello")
    .padding()
    .glassEffect(.clear.interactive().tint(.red))
// Backport
Text("Hello")
    .padding()
    .backportGlassEffect(.clear.interactive().tint(.red))
```
### Button Styles
BackGlass adds `.glassBackport` and `.glassProminentBackport` button styles.

On *OS 26+, they use `.glass` and `.glassProminent` button styles

On *OS <=18, they use `.bordered` and `.borderedProminent` respectively
