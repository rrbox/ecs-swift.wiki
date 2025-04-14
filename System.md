## Usage

A System is defined as a pure function.

```swift
func mySystem(
    commands: Commands,
    position: Query2<Entity, Position>,
    love: Query3<Heart, Memories, Trust>
) {
    // Your wonderful logic here
}
```

Then, simply connect this function to the World. Once connected, it will automatically run whenever World/update(_:) is called!

```swift
let world = World()
    .addSystem(.update, mySystem(commands:position:love:))

world.setupWorld()

world.update(-1) // first frame (start up)
world.update(0) // love!
world.update(1) // love!
world.update(2) // love!
world.update(3) // love!
```
