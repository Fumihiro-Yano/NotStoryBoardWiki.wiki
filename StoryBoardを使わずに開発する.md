## 手順1

### AppDelegateの変更
AppDelegateを以下のように変更
* navigationControllerを生成
* applicationメソッド内を変更

```
import UIKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?
    //navigationControllerを追加
    var navigationController: UINavigationController?
    
    func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
        navigationController = UINavigationController()
        let viewController: ViewController = ViewController()
        
        self.window = UIWindow(frame: UIScreen.mainScreen().bounds)
        
        //rootViewControllerにviewControllerを指定
        self.window!.rootViewController = viewController
        
        self.window!.backgroundColor = UIColor.whiteColor()
        self.window!.makeKeyAndVisible()

        
        return true
    }
```

## 手順2

### StoryBoardを削除する


## 手順3

### xcodeprojのMain Interfaceをからにする。
   xcodeproj -> `Development info` -> Main Interface内のMainを消す。

