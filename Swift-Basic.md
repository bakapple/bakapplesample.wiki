#Swift

##Basic

-try catch

> do {
>                 try コマンド
>             }
>             catch {
>             }

-for文

> for i in 1..<10 {
>     print("i: \(i)")
> }

> // 配列

> let arrayData = [3, 5, 8, 10]

> for data in arrayData {
>     print("data: \(data)")
> }

> for num in stride(from: 10, to: 50, by: 3) {
>     print("num: \(num)")
> }


https://qiita.com/funafuna/items/4da8016b2d1e13cec538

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

> protocol greetingDelegate {

>     func sayHello()
>     func sayName()
>     func sayAge()
> }

> extension greetingDelegate {

>     // デフォルト実装
>     // プロトコル適合先で実装しなくてもエラーにならなくなる

>     func sayAge() {
>         print("My age is 10")
>     }
> }

https://qiita.com/s_emoto/items/04505ed549178555b10b