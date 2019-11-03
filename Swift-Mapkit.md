#Annotation

-ピンを長押しした地点にドロップさせる

> import UIKit
> import MapKit

> class ViewController: UIViewController, MKMapViewDelegate {

>     var myMapView: MKMapView!

>     override func viewDidLoad() {
>         super.viewDidLoad()

>         // MapViewを生成.
>         myMapView = MKMapView()
>         myMapView.frame = self.view.frame

>         // デリゲートを設定.
>         myMapView.delegate = self

>         // 経度、緯度を生成.
>         let myLatitude: CLLocationDegrees = 37.331741
>         let myLongitude: CLLocationDegrees = -122.030333

>         // 中心点を指定.
>         let center: CLLocationCoordinate2D = CLLocationCoordinate2DMake(myLatitude, myLongitude)

>         // MapViewに中心点を設定.
>         myMapView.setCenter(center, animated: true)

>         // 縮尺(表示領域)を指定.
>         let mySpan: MKCoordinateSpan = MKCoordinateSpan(latitudeDelta: 0.1, longitudeDelta: 0.1)
>         let myRegion: MKCoordinateRegion = MKCoordinateRegionMake(center, mySpan)

>         // MapViewにregionを追加.
>         myMapView.region = myRegion

>         // viewにMapViewを追加.
>         self.view.addSubview(myMapView)

>         // 長押しのUIGestureRecognizerを生成.
>         let myLongPress: UILongPressGestureRecognizer = UILongPressGestureRecognizer()
>         myLongPress.addTarget(self, action: #selector(ViewController.recognizeLongPress(sender:)))

>         // MapViewにUIGestureRecognizerを追加.
>         myMapView.addGestureRecognizer(myLongPress)
>     }

>     /*
>      長押しを感知した際に呼ばれるメソッド.
>      */
>     func recognizeLongPress(sender: UILongPressGestureRecognizer) {

>         // 長押しの最中に何度もピンを生成しないようにする.
>         if sender.state != UIGestureRecognizerState.began {
>             return
>         }

>         // 長押しした地点の座標を取得.
>         let location = sender.location(in: myMapView)

>         // locationをCLLocationCoordinate2Dに変換.
>         let myCoordinate: CLLocationCoordinate2D = myMapView.convert(location, toCoordinateFrom: myMapView)

>         // ピンを生成.
>         let myPin: MKPointAnnotation = MKPointAnnotation()

>         // 座標を設定.
>         myPin.coordinate = myCoordinate

>         // タイトルを設定.
>         myPin.title = "タイトル"

>         // サブタイトルを設定.
>         myPin.subtitle = "サブタイトル"

>         // MapViewにピンを追加.
>         myMapView.addAnnotation(myPin)
>     }

>     /*
>      addAnnotationした際に呼ばれるデリゲートメソッド.
>      */
>     func mapView(_ mapView: MKMapView, viewFor annotation: MKAnnotation) -> MKAnnotationView? {

>         let myPinIdentifier = "PinAnnotationIdentifier"

>         // ピンを生成.
>         let myPinView = MKPinAnnotationView(annotation: annotation, reuseIdentifier: myPinIdentifier)

>         // アニメーションをつける.
>         myPinView.animatesDrop = true

>         // コールアウトを表示する.
>         myPinView.canShowCallout = true

>         // annotationを設定.
>         myPinView.annotation = annotation

>         return myPinView
>     }

>     override func didReceiveMemoryWarning() {
>         super.didReceiveMemoryWarning()
>     }
> }

https://docs.fabo.io/swift/mapkit/006_pin.html

-

//選択したアノテーションにボタンを追加する
    func mapView(_ mapView: MKMapView, viewFor annotation: MKAnnotation) -> MKAnnotationView? {
        //ユーザーにアノテーションが適用されるのを防ぐ
        if annotation is MKUserLocation {
            return nil
        }

        let pinID = "pin"
        var annotationView = mapView.dequeueReusableAnnotationView(withIdentifier: pinID) as? MKMarkerAnnotationView
        if annotationView == nil {
            annotationView = MKMarkerAnnotationView(annotation: annotation, reuseIdentifier: pinID)
        } else {
            annotationView?.annotation = annotation
        }

        //マーカー設置の時アニメーションをつける
        annotationView?.animatesWhenAdded = true
        //マーカーアノテーションにコールアウトを表示
        annotationView?.canShowCallout = true
        //コールアウトを表示 ☆★☆★☆★これがないとタップしてもコールアウトが表示されない☆★☆★☆★
        let centerButton = UIButton()
        centerButton.frame = CGRect(x: 0, y: 0, width: 80, height: 40)
        centerButton.setTitle("バブル", for: UIControlState.normal)
        annotationView?.detailCalloutAccessoryView = centerButton

        //左ボタンをアノテーションビューに追加する。
        let leftButton = UIButton()
        leftButton.frame = CGRect(x: 0, y: 0, width: 40, height: 40)
        leftButton.setTitle("左", for: UIControlState.normal)
        leftButton.setTitleColor(UIColor.black, for: UIControlState.normal)
        annotationView?.leftCalloutAccessoryView = leftButton


        //右ボタンをアノテーションビューに追加する。
        let rightButton = UIButton()
        rightButton.frame = CGRect(x: 0, y: 0, width: 40, height: 40)
        rightButton.setTitle("右", for: UIControlState.normal)
        rightButton.setTitleColor(UIColor.black, for: UIControlState.normal)
        annotationView?.rightCalloutAccessoryView = rightButton

        return annotationView
        }

    //吹き出しアクササリー押下時の呼び出しメソッド
    func mapView(_ mapView: MKMapView, annotationView view: MKAnnotationView, calloutAccessoryControlTapped control: UIControl) {
        // !!!!☆★☆★　型キャストでmarkerTintColorを使えるようにする
        //if letの範囲をif~else~全体にすることでelseでもmarkerTintColorを使えるようにする
        if let annotationView = view as? MKMarkerAnnotationView {
            if(control == view.leftCalloutAccessoryView) {

                    annotationView.markerTintColor = .blue

            } else {
                mapView.removeAnnotation(view.annotation!)
                //マーカーを赤に戻さないと、青にして削除した後に追加したマーカーが青になる
                annotationView.markerTintColor = .red
            }
        }
    }