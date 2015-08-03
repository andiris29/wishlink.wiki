# 关于在 App 未运行时获取地理位置

### iOS
可以通过注册 Significant change 来被动获得当前地址。

* 被动行为触发场景（由 iOS 决定，无法更改或配置）
  * 触发场合为手机切换基站
  * 关开飞行模式
  * 等

* App 未运行时包括
  * 手机关机再打开后未启动 App
  * 用户通过 iOS 关闭App

### [TBD] Android


### References
* [Android - Location Strategies](http://developer.android.com/guide/topics/location/strategies.html)
* [iOS - Getting the User’s Location](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/LocationAwarenessPG/CoreLocation/CoreLocation.html)