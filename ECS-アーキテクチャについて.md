ECS についての解釈を書こうかなと思っています。しばし待たれよ。

---

ECS はゲーム開発のアーキテクチャのひとつで、ゲーム内の要素を Entity, Component, System の3種類に分けて考えるというものです。

- Entity はゲーム内に存在する「物」を表現します。
- Component は Entity に紐づけられた「データ」です。
- System は Entity の「ふるまい」です。

### Entity

実装的なことを述べると、Entity は単なる ID とすることが最近の主流のようです。`ecs-swift` でも ID として実装しています。この ID を使用して、ゲーム内にて一括管理されている「データ（詳細は Component を参照）」にアクセスします。Entity を ID として複数のデータと紐づけることで、Entity があたかもデータの塊であるかのように振る舞わせることができるます。

### Component

ゲーム内に存在する「物（= Entity）」の特徴を示すためには、さまざまな種類のデータを用意する必要があります。このようなデータをひと括りにして Component と呼ぶようです。Swift で Component という概念を定義するなら protocol が最適です。なぜなら、ライブラリを使うであろう人が定義する「データ」を `protocol Component` で簡単に抽象化できるからです。`ecs-swift` でも Component は protocol で定義しているので、割と何でもかんでもデータとして扱えます。

### System