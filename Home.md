# Home
このWikiでは、このリポジトリでのゲーム開発に関する情報を記載ページを集めています

## 一覧
- [GitHubの使用法](https://github.com/Elise3993/TeamGameDevBootcamp/wiki/GitHub%E3%81%AE%E4%BD%BF%E7%94%A8%E6%B3%95%EF%BC%88%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E6%88%A6%E7%95%A5%E3%80%81Projects%E3%80%81Issue%E7%AD%89%E3%81%AE%E5%88%A9%E7%94%A8%E3%83%AB%E3%83%BC%E3%83%AB%EF%BC%89)
- 使用したいUnityのライブラリ
- [デザインパターン一覧](https://zenn.dev/twugo/books/21cb3a6515e7b8/viewer/9d5b53)
- [参考資料まとめ](https://github.com/Elise3993/TeamGameDevBootcamp/wiki/%E5%8F%82%E8%80%83%E8%B3%87%E6%96%99)
- [VContainerの概略と使用法](https://github.com/Elise3993/TeamGameDevBootcamp/wiki/VContainer)
- [テンプレの解説](https://github.com/Elise3993/TeamGameDevBootcamp/wiki/%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%81%AE%E8%A7%A3%E8%AA%AC)

```mermaid
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish
    Animal <|-- Zebra
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    Animal: +mate()
    class Duck{
      +String beakColor
      +swim()
      +quack()
    }
    class Fish{
      -int sizeInFeet
      -canEat()
    }
    class Zebra{
      +bool is_wild
      +run()
    }
```