### 通用
* `打开 App` user/get
* `打开 App` user/loginAsGuest
* `极光` user/bindRegistrationId

* `追踪位置` geo/trace

### U01-Login
* `登陆` user/login
* `微博登陆` user/loginViaWeibo
* `微信登陆` user/loginViaWeixin

### U06-Register
* `发送验证码` user/requestBindMobile
* `注册` user/bindMobile
* `注册` user/register

### U01-Login
* `微信登录` user/loginViaWeixin
* `微信登录` user/loginViaWeibo

### U02-User
##### U02-User_recommend
* `初始化` itemFeeding/recommendation

##### U02-User_favorite
* `初始化` itemFeeding/favorite

##### U02-User_buyer
* `初始化` tradeFeeding/asBuyer
* `浏览时` trade/read

##### U02-User_seller
* `初始化` tradeFeeding/asSeller
* `浏览时` trade/read

### U02-User_setting
* `登出` user/logout
* `登出` user/unbindRegistrationId
* `编辑昵称` user/update
* `编辑支付宝账户` user/update
* `编辑头像` user/updatePortrait
* `编辑背景` user/updateBackground

### U04-ReceiverList
* `删除` user/removeReceiver

### U05-CreateReceiver
* `保存` user/saveReceiver

### U07-TradeDetail_buyer
* `初始化` trade/query
* `撤单` trade/cancel
* `确认收货` trade/receipt
* `投诉` trade/complaint

### U07-TradeDetail_seller
* `初始化` trade/query
* `取消抢单` trade/unassign
* `投诉` trade/complaint

### T01-Search
* `初始化` trend/keywords
* `初始化` report/numTrades
* `每隔2秒` report/numTrades
* `初始化` user/get
* `输入关键字` suggestion/any

### T02-SearchResult
* `初始化` itemFeeding/search
* `搜索` itemFeeding/search
* `点击五角星` item/favorite, item/unfavorite

### T03-SearchHelper
* `初始化` trend/country
* `初始化` trend/brand
* `初始化` trend/category

### T04-CreateWish
* `输入品名` suggestion/name
* `输入国家` suggestion/country
* `输入品牌` suggestion/brand
* `发布` item/create
* `发布` trade/create

### T05-Pay
* `支付` trade/updateReceiver
* `支付` trade/prepay
* `支付` trade/postpay

### T06-Item
* `初始化` tradeFeeding/byItem
* `选择城市` tradeFeeding/byItem
* `跟单` trade/create
* `点击五角星` item/favorite, item/unfavorite

### T07-Deliver
* `发货` trade/deliver

### T08-CreateComplaint
* `提交` trade/complaint

### T11-SearchSuggestion
* `未输入关键字` user/get
* `输入关键字` suggestion/any
* `清空历史纪录` user/clearSearchHistory

### T11-SearchSuggestion-name
* `输入关键字` suggestion/name

### T11-SearchSuggestion-brand
* `未输入关键字` trend/brand
* `输入关键字` suggestion/brand

### T11-SearchSuggestion-country
* `未输入关键字` trend/country
* `输入关键字` suggestion/country

### T14-AssignToMeConfirm
* `抢单` trade/assignToMe
