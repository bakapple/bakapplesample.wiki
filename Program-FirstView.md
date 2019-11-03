#Keyboard

-[Swift 4.2] キーボード表示時に画面をずらして、TextField等が隠れないようにする[iOS 12]

 // MARK: - ライフサイクル
> 
>     override func viewWillAppear(_ animated: Bool) {
>         super.viewWillAppear(animated)
>         configureObserver()  //Notification発行
>     }


>     // MARK: - Notification

>     /// Notification発行
>     func configureObserver() {
>         let notification = NotificationCenter.default
>         notification.addObserver(self, selector: #selector(keyboardWillShow(_:)),
>                                  name: UIResponder.keyboardWillShowNotification, object: nil)
>         notification.addObserver(self, selector: #selector(keyboardWillHide(_:)),
>                                  name: UIResponder.keyboardWillHideNotification, object: nil)
>         print("Notificationを発行")
>     }

>     /// キーボードが表示時に画面をずらす。
> 
>     @objc func keyboardWillShow(_ notification: Notification?) {
>         guard let rect = (notification?.userInfo?[UIResponder.keyboardFrameBeginUserInfoKey] as? NSValue)?.cgRectValue,
>             let duration = notification?.userInfo?[UIResponder.keyboardAnimationDurationUserInfoKey] as? TimeInterval else { return }
>         UIView.animate(withDuration: duration) {
>             let transform = CGAffineTransform(translationX: 0, y: -(rect.size.height))
>             self.view.transform = transform
>         }
>         print("keyboardWillShowを実行")
>     }

>     /// キーボードが降りたら画面を戻す
> 
>     @objc func keyboardWillHide(_ notification: Notification?) {
>         guard let duration = notification?.userInfo?[UIResponder.keyboardAnimationCurveUserInfoKey] as? TimeInterval else { return }
>         UIView.animate(withDuration: duration) {
>             self.view.transform = CGAffineTransform.identity
>         }
>         print("keyboardWillHideを実行")
>     }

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

-UINavigationBarをスクロールで表示/非表示させる方法【TableView】【ライブラリなし】

>         //ナビゲーション表示
>
>         navigationController?.setNavigationBarHidden(false, animated: true)
> 
> 
>         //ナビゲーション隠す
> 
>         navigationController?.setNavigationBarHidden(true, animated: true)

https://qiita.com/suzuhiroruri@github/items/99e6363bc83198eb45f5

#実験

##Storyboard上のTableViewのCellから少ないカスタマイズで高さを取得する実験


>         //不使用
>         //Cell内のセルのサイズを取得して高さを返す
>         let cell:HomeMenuCell = tableView.cellForRow(at: indexPath)!
>         if ( cell == nil ) {
>             return super.tableView(tableView, heightForRowAt: indexPath)
>         }
>         
>         //Error
> //        do {
>             try height = Double(cell.frame.size.height)
>         } catch { print("error") }
>     
>         //Error
>         if ( height < 0 ) {
>             height = Double(cell.subviews.first!.frame.size.height)
>         }
>     
>         //Error
>         for cell in cell.subviews {
>             if Double(height) < Double(cell.frame.size.height) {
>                 height = Double(cell.frame.size.height)
>             }
>         }

>         //Error
>         height = Double(cell.contentView.frame.size.height)
>     
>         for cell in cell.contentView.subviews {
>             if Double(height) < Double(cell.frame.size.height) {
>                 height = Double(cell.frame.size.height)
>             }
>         }

