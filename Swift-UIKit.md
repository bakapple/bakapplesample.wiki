#UIImage

-Swiftで透明なUIImageを生成する

> private func toumeiImage(size: CGSize) -> UIImage? {
>     UIGraphicsBeginImageContextWithOptions(size, false, UIScreen.main.scale)
>     guard let context = UIGraphicsGetCurrentContext() else {
>         return nil
>     }

>     // 背景を透明で塗りつぶす
>     context.setFillColor(UIColor.clear.cgColor)
>     let rect = CGRect(origin: .zero, size: size)
>     context.fill(rect)

>     // 画像に変換する
>     let toumeiImage = UIGraphicsGetImageFromCurrentImageContext()
>     UIGraphicsEndImageContext()

>     guard let image = toumeiImage else {
>         return nil
>     }

>     return image
> }

https://fromatom.hatenablog.com/entry/2017/07/14/222855

#UIPicker

> extension ViewController : UIPickerViewDelegate, UIPickerViewDataSource {
>  
>     // ドラムロールの列数
>     func numberOfComponents(in pickerView: UIPickerView) -> Int {
>         return 1
>     }
>     
>     // ドラムロールの行数
>     func pickerView(_ pickerView: UIPickerView, numberOfRowsInComponent component: Int) -> Int {
>         /*
>          列が複数ある場合は
>          if component == 0 {
>          } else {
>          ...
>          }
>          こんな感じで分岐が可能
>          */
>         return list.count
>     }
>     
>     // ドラムロールの各タイトル
>     func pickerView(_ pickerView: UIPickerView, titleForRow row: Int, forComponent component: Int) -> String? {
>         /*
>          列が複数ある場合は
>          if component == 0 {
>          } else {
>          ...
>          }
>          こんな感じで分岐が可能
>          */
>         return list[row]
>     }
>     
>     /*
>     // ドラムロール選択時
>     func pickerView(_ pickerView: UIPickerView, didSelectRow row: Int, inComponent component: Int) {
>         self.textField.text = list[row]
>     }
>      */
> }



https://www.egao-inc.co.jp/programming/swift_uipickerview/