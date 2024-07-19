ここに tips を書く。

## Assetを追加したいとき
manifest.jsonから追加する

[Unitask導入](https://github.com/Elise3993/TeamGameDevBootcamp/pull/14) や [VContainer導入](https://github.com/Elise3993/TeamGameDevBootcamp/pull/8)参照

## プロパティの省略形
```csharp
private final int _maxHp;
public int maxHp { get { return _maxHp; }}
// public int maxHp => _maxHp; これが上と一緒の意味になる
```
