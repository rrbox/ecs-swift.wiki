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

概要

Query クラス群は、システムの柔軟なデータクエリ機能を提供するためのクラスセットです。このクラス群は以下の特徴を持っています。

- 直接インスタンス化できない: コンストラクタは private で定義されています。
- サブクラス化できない: 各クラスは final 修飾子が付与されており、継承できません。
- 型安全性を提供: 型パラメータに Component プロトコルに準拠した型を指定する必要があります。
- 柔軟な構造: パラメータ数に応じて Query2, Query3 といったクラスが用意されており、最大で 10 個の型パラメータをサポートします。