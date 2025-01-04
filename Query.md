query に関する情報を少し深めに書いていきます。

Query の特徴

- 関数（システム）の引数に配置して利用します。
- World から条件に則した Entity を引っ張り、システム内で利用する用途で使います。
- Entity の条件は「特定の Component を所有しているか？」です。

>[!NOTE]
>
> This page is under construction

Features of Queries

- Queries are used by placing them as arguments in functions (systems).
- They retrieve Entities from the World based on specific conditions and are used within systems.
- The condition for Entities is whether they "own a specific Component."

---

## 概要

Query クラス群は、システムの柔軟なデータクエリ機能を提供するためのクラスセットです。このクラス群は以下の特徴を持っています。

- 直接インスタンス化できない: コンストラクタは private で定義されています。
- サブクラス化できない: 各クラスは final 修飾子が付与されており、継承できません。
- 型安全性を提供: 型パラメータに Component プロトコルに準拠した型を指定する必要があります。
- 柔軟な構造: パラメータ数に応じて Query2, Query3 といったクラスが用意されており、最大で 10 個の型パラメータをサポートします。

## クラス設計

1. Query クラスの構造

```swift
public final class Query<T: Component> {
    private init() {
    
    }
}
```

2. Query2 以降のクラス構造

複数の型パラメータに対応するため、Query2, Query3 といったクラスが用意されています。これにより、柔軟に複数のデータ型をクエリで扱うことができます。

```swift
/// 2 つの `Component` 型を対象とするクエリ。
public final class Query2<T1: Component, T2: Component> {
    private init() {
        // インスタンス化を防ぐための private コンストラクタ
    }
}
```

> [!TIP]
>
> `Query2` 以降のクラスは、Swift Macros によって自動生成されています。直接コードベースに定義はありません。

## 使用方法

### システム関数への引数として利用

Query クラスは直接インスタンス化されないため、通常はシステム側でインスタンスが生成され、以下のように使用されます。

例: System 関数での使用

```swift
/// 例: `Position` コンポーネントに基づくクエリを使用するシステム関数
func exampleSystem(query: Query<Position>) {
    // クエリを使用してシステムロジックを実行
}

func exampleSystemWithMore(query: Query10<ComponentA, ComponentB, ComponentC, ComponentD, ComponentE, ComponentF, ComponentG, ComponentH, ComponentI, ComponentJ>) {
    // 最大 10 個の型パラメータに対応
}

```
