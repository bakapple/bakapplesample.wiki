#Swift

##Basic

-random

IntやFloat

> // 1から10までのIntを生成
> let iValue = Int.random(in: 1 ... 10)
> print(iValue)
>  
> // 1から3未満のFloatを生成
> let fValue = Float.random(in: 1 ..< 3)
> print(fValue)

コレクションから要素をランダム

> // コレクションからランダムに値を取得
> let animals = ["cat", "dog", "pig", "horse", "kangaroo"]
> animals.randomElement()! // 配列が空ではないことが自明なので強制アンラップしてよい
>  
> var values = [String]()
>  
> if let randomValue = values.randomElement() {
>     // 空のコレクションの場合はrandomElement()はnilを返すので、if let等を使いアンラップする
> }

コレクションの要素をシャッフル

// シャッフル
let shuffledAnimals = animals.shuffled()
print(shuffledAnimals) // ex. ["horse", "pig", "dog", "kangaroo", "cat"]


https://dev.classmethod.jp/smartphone/iphone/wwdc18-random-number-generator/

##Delegate Pattern

-【Swift】delegate実装の流れ

https://qiita.com/s_emoto/items/04505ed549178555b10b