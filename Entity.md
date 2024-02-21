entity に関する情報を少し深めに書いていきます。

`swift-ecs`では、`Entity`型のインスタンスを ECS における Entity として扱います。

`Entity`は Swift の構造体によって定義され、値型の特徴を持ちます。

```swift
struct Entity
```

`Entity`は直接インスタンス化できません。`Commands`型のインスタンスから生成します。

```swift
let entity: Entity = commands.spawn().id()
```