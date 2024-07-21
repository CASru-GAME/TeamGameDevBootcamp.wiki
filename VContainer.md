# DIとは
- 外部から必要なインスタンスを渡すのがDI(Dependency Injection)
- これを自動で行ってくれるのがDIコンテナ

# 使い方
- 事前に使いたいものをコンテナに登録しておく。
- アノーテーションで指定する。`[inject]`

## 具体的な使い方

[wiki](https://vcontainer.hadashikick.jp/ja/getting-started/hello-world)を読もう!

参照したいクラスを`RefClass`とする
```csharp
namespace MyGame
{
    public class RefClass
    {
        public void Hello()
        {
            UnityEngine.Debug.Log("Hello world");
        }
    }
}
```
まず、`GameLifetimeScope.cs`などの「LifetimeScope」で名前が終わるスクリプトを作成する。
このスクリプトが一つのDIコンテナを生成するらしい。
```csharp
using VContainer;
using VContainer.Unity;

namespace MyGame
{
    public class GameLifetimeScope : LifetimeScope
    {
        protected override void Configure(IContainerBuilder builder)
        {
             builder.Register<RefClass>(Lifetime.Singleton);
        }
    }
}
```
この`GameLifetimeScope.cs`をオブジェクトにアタッチすればOK

このrefClassを参照して使うには
```csharp
using VContainer;
using VContainer.Unity;

namespace MyGame
{
    public class GamePresenter
    {
        readonly RefClass refClass;

        public GamePresenter(RefClass refClass)
        {
            this.refClass = refClass;
        }
    }
}
```
このようにコンストラクタでできます。

```mermaid
classDiagram
    class RefClass{
        Hello()
    }
    class GameLifeTimeScope{
        <<DI Container>>
        Configure()
    }
    class GamePresenter{
        -RefClass refClass
        +GamePresenter(RefClass refClass)
    }

    GameLifeTimeScope<..RefClass : Register
    GamePresenter <.. GameLifeTimeScope : Inject
```

しかし、MonoBehaviourを継承しているクラスはコンストラクタを使うことができないため、Method Injectionを使用してください。
```csharp
float speed;
[Inject]
public void Construct(GameSettings settings)
{
    speed = settings.speed;
}
```

# DIコンテナのメリット
- 実装(instance)に依存せず、抽象(interface)にのみ依存しているため実装の差し替えが行える。
- あるクラスの機能を使うにはの宣言が必要であり、依存関係がわかりやすい。
- その結果不要なクラスの利用がなくなり、役割分担が明確になる。

# DIコンテナの注意点
## 網の目依存
- DIコンテナで管理されているオブジェクトを思うままに関連付けすると、実際にはありえないような依存関係を作り出してしまう。
- そのため何でもかんでもDIコンテナに登録してはいけない。