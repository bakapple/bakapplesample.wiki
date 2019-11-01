#Keyboard

-[Swift 4.2] キーボード表示時に画面をずらして、TextField等が隠れないようにする[iOS 12]

https://qiita.com/Riscait/items/e907c6dcd43a52e1b782

-【Swift】TextFieldのキーボードを閉じる方法3選

https://qiita.com/jumpyoshim/items/4b8b5f2297910d7f3d1b

-uitextFieldを角丸にする

https://teratail.com/questions/46312

> textField.borderStyle = .None
> textField.layer.cornerRadius = 5
> textField.layer.borderColor = UIColor.lightGrayColor().CGColor
> textField.layer.borderWidth  = 1
> textField.layer.masksToBounds = true

-UITextFieldに余白（パディング、マージン）を持たせる【正攻法】

https://tech-tokyobay.manju.tokyo/archives/369

> //入力したテキストの余白
>     override func textRect(forBounds bounds: CGRect) -> CGRect {
>         return bounds.insetBy(dx: 10.0, dy: 0.0)
>     }
>     
>     //編集中のテキストの余白
>     override func editingRect(forBounds bounds: CGRect) -> CGRect {
>         return bounds.insetBy(dx: 30.0, dy: 0.0)
>     }
>     
>     //プレースホルダーの余白
>     override func placeholderRect(forBounds bounds: CGRect) -> CGRect {
>         return bounds.insetBy(dx: 50.0, dy: 0.0)
>     }

-How To Change UITextfield Placeholder Color in Swift 3.0

https://iosdevcenters.blogspot.com/2016/11/how-to-change-uitexefield-placeholder.html

-[Swift4/Cocoa] AVPlayerViewとNotificationCenterで動画をループ再生

https://joyplot.com/documents/2018/06/23/swift-avplayerview-loop/