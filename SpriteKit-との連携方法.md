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
           .addResource(SceneResource(self))
    }
    
    override func update(_ currentTime: TimeInterval) {
        self.world.update(currentTime)
    }
}
```