#Swift

##Basic

-try catch

> do {
>                 try コマンド
>             }
>             catch {
>             }

-enum

> /// Enum定義

> enum LanguageColor: String {
>     case javascript
>     case swift

>     var color: String {
>         switch self {
>         case .javascript: return "f1e05a"
>         case .swift: return "f9332e"
>         }
>     }
> }

> // 使うところ

> let language1: String = "javascript"

> if let color = LanguageColor(rawValue: language1)?.color {
>     print(color)
>     //=> f1e05a
> }

> let language2: String = "swift"

> if let color = LanguageColor(rawValue: language2)?.color {
>     print(color)
>     //=> f9332e
> }

https://teratail.com/questions/130795

-日付
https://qiita.com/tatetate55/items/dd194736a37c1ec4fe63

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

-while文

> var count = 0
> var total = 0
> while count < 5 {
>     count += 1
>     total += count
> }
> print("count: \(count) total: \(total)")

> var count = 1
> repeat {
>     print("処理実行") // repeat-while文のため、この処理は最低1回実行される
>     count += 1
> } while(count < 1)

https://qiita.com/funafuna/items/4da8016b2d1e13cec538

-SwiftでIntをUInt32に変換する

var x = UInt32(yourInt)

https://codeday.me/jp/qa/20190101/97140.html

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

-文字列変換

https://qiita.com/HIRO-NET/items/b9720ccb3c86e85e5872

-文字列除去

> let nonewline = text.components(separatedBy: .whitespacesAndNewlines).joined(separator: " ")

https://qiita.com/Yokemura/items/0beac5be04118c4a9774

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

#Storyboard

-Codeから取得

> let storyboard = UIStoryboard(name: "Main", bundle: nil)
> let vc = storyboard.instantiateViewController(withIdentifier: "ViewController")

#Device

-Device向きの取得

https://qiita.com/shirahama_x/items/dd4ce9851c2cc0a1cae1