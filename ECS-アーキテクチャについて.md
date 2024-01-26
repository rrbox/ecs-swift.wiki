ECS についての解釈を書こうかなと思っています。しばし待たれよ。

---

ECS はゲーム開発のアーキテクチャのひとつで、ゲーム内の要素を Entity, Component, System の3種類に分けて考えるというものです。

- Entity はゲーム内に存在する「物」を表現します。
- Component は Entity に紐づけられた「データ」です。
- System は Entity の「ふるまい」です。

### Entity

実装的なことを述べると、Entity は単なる ID とすることが最近の主流のようです。`ecs-swift` でも ID として実装しています。

### Component

### System