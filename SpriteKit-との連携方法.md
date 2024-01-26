モジュール `Graphic2D` を使用します。

```swift
import ECS_Graphic
```

> [!IMPORTANT]
> このモジュール名は今後変更される可能性が高いです。

このモジュールを使うと、`SceneResource<T>` リソースと `EntityCommands.setGraphic(_:)` 関数が使用できるようになります。

まずはあなたの World に `SceneResource<T>` を追加します。

```swift
import SpriteKit
import ECS
import ECS_Graphic

class Scene: SKScene {
    weak var world: World!
    
    override func didMove(to view: SKView) {
        self.world = World()
           .addResource(SceneResource(self)) // add
    }
    
    override func update(_ currentTime: TimeInterval) {
        self.world.update(currentTime)
    }
}
```

グラフィックを追加する場合は以下のようなシステムを作成します:

```swift
import SpriteKit
import ECS
import ECS_Graphic

func spawnRectangle(commands: Commands) {
    commands.spawn()
        .setGraphic(SKSpriteNode(color: .white, size: CGSize(width: 32, height: 32)))
}
```

Entity に紐づらけられたグラフィックを操作する場合は以下のようなシステムを作成します:

```swift
func move(query: Query<Graphic<SKNode>>) {
    query.update { _, node in
        node.position.x += 1
    }
}
```

> [!TIP]
> `SKSpriteNode.size` のような固有のプロパティを使用する場合は `Graphic<SKSpriteNode>` でクエリします。