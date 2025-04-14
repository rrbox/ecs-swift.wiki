system に関する情報を少し深めに書いていきます。

## 使い方

System は純粋な関数として定義します。

```swift
func mySystem(
    commands: Commands,
    position: Query2<Entity, Position>,
    love: Query3<Heart, Memories, Trust>
) {
    // あなたの素敵な処理
}
```

あとはこの関数を World に接続すると、`World/update(_:)` の実行に合わせて勝手に動いてくれるようになります！

```swift
let world = World()
    .addSystem(.update, mySystem(commands:position:love:))

world.setupWorld()

world.update(-1)
world.update(0)
world.update(1)
world.update(2)
world.update(3)
```
