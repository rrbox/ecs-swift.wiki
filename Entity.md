In `swift-ecs`, instances of the `Entity` type are treated as Entities in the ECS.

`Entity`s are defined using Swift structs, inheriting the characteristics of value types.

```swift
struct Entity
```

The `Entity` type cannot be instantiated directly. Instead, it is created through an instance of the `Commands` type and is fully managed within the `World`.

```swift
func createEntity(commands: Commands) {
    let entity: Entity = commands.spawn().id()
}
```