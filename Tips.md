ここに tips を書く。

## Assetを追加したいとき
manifest.jsonから追加する

[Unitask導入](https://github.com/Elise3993/TeamGameDevBootcamp/pull/14) や [VContainer導入](https://github.com/Elise3993/TeamGameDevBootcamp/pull/8)参照

## プロパティの省略形と説明
```csharp
private readonly int _maxHp;
public int maxHp { get { return _maxHp; }}
// public int maxHp => _maxHp; これが上と一緒の意味になる
```
`private readonly int _maxHp` は `private` なので他の外のクラスでは読めないし、`readonly` だから代入できない(けど、コンストラクタを通じては代入できる)
だからコンストラクタで１回決めたら不変になる

`public int maxHp { get {return _maxHp;} }` は外のクラスが `maxHp` を確認したいときのための変数

`{ get {return _maxHp; }}` で外部で `maxHp` をとると`get` プロパティによって `_maxHp` が返される

ちなみにプロパティに `set` はないので `maxHp` への代入は禁止される

## PRのdiffの見方
実際PRのdiffは何と何を比較しているかという点はみんな意識した方がいいと思うので調べました。

以下の文献を参照してください。

- https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-comparing-branches-in-pull-requests
- https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request#changing-the-branch-range-and-destination-repository
- https://qiita.com/m-yamazaki/items/e57e357116e95ae370dc