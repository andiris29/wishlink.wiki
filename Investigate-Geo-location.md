# 关于在 App 未运行时获取地理位置

## iOS
### 可以通过注册 Significant change 来被动获得当前地址。

* 被动行为触发场景（由 iOS 决定，无法更改或配置）
  * 触发场合为手机切换基站
  * 关开飞行模式
  * 等

* App 未运行时包括
  * 手机关机再打开后未启动 App
  * 用户通过 iOS 关闭App

### E.g.

    func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
        self._registerSignificantChange();
        // Override point for customization after application launch.
        return true
    }
    func _registerSignificantChange() {
        if(CLLocationManager.locationServicesEnabled()) {
            if (nil == locationManager) {
                locationManager = CLLocationManager();
                locationManager.delegate = self;
                locationManager.requestAlwaysAuthorization();
            }
            // This is also the hardest location type to test for since you can't use the simulator either.
            // I'm not sure if they have fixed it to work with the GPX files for 6.0,
            // but the significant location change api did not work at all in the simulator prior to iOS 6.
            locationManager.startMonitoringSignificantLocationChanges();
        }
    }
    //MARK: CoreLocationManagerDelegate
    func locationManager(manager: CLLocationManager!, didUpdateLocations locations: [AnyObject]!){
        var location:CLLocation = locations[locations.count-1] as! CLLocation
        if (location.horizontalAccuracy > 0) {
            self._notify(location);
        }
    }

## [TBD] Android

## Geo coding/decoding
https://developers.google.com/maps/documentation/geocoding/intro
https://developers.google.com/maps/documentation/geocoding/intro#ReverseGeocoding

## Country code
http://www.iso.org/iso/home/standards/country_codes.htm
https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3#Uses_and_applications

## References
* [Android - Location Strategies](http://developer.android.com/guide/topics/location/strategies.html)
* [iOS - Getting the User’s Location](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/LocationAwarenessPG/CoreLocation/CoreLocation.html)