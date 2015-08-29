# 应用服务器 Nodejs

### 地理位置
* geo/trace
  * 初次打开 app
  * [app-ios] SignificantLocationChange

### 用户
* user/get
  * 打开 app 自动登录
* user/loginViaWeixin
  * U01-Login 微信登录
* user/loginViaWeibo
  * U01-Login 微博登录
* user/logout
  * U03-UserSetting 登出
* user/update
  * U03-UserSetting 编辑昵称
  * U03-UserSetting 编辑支付宝账户
* user/updatePortrait
  * U03-UserSetting 编辑头像
* user/updateBackground
  * U03-UserSetting 编辑背景
* user/saveReceiver
  * U05-CreateReceiver 保存
* user/removeReceiver
  * U04-ReceiverList 删除

### 搜索
* search/search
  * T02-SearchResult 初始化
  * T02-SearchResult 搜索

### 搜索建议
* suggestion/name
  * T04-CreateWish 输入品名
* suggestion/country
  * T04-CreateWish 输入国家
* suggestion/brand
  * T04-CreateWish 输入品牌
* suggestion/any
  * T01-Search 输入关键字
  * T02-SearchResult 输入关键字
  * T02-SearchHelper 输入关键字

### 搜索趋势
* trend/keywords
  * T01-Search 初始化
  * T01-Search 每隔6秒
* trend/country
  * T03-SearchHelper 初始化
* trend/brand
  * T03-SearchHelper 初始化
* trend/category
  * T03-SearchHelper 初始化

### 报表
* report/numTrades
  * T01-Search 初始化
  * T01-Search 每隔2秒

### 商品
* item/publish
  * T04-CreateWish 发布
* item/approve
  * [admin]
* item/disapprove
  * [admin]
* item/favorite
  * T02-SearchResult 点击五角星
  * T06-Item 点击五角星
* item/unfavorite
  * T02-SearchResult 点击五角星
  * T06-Item 点击五角星
* item/updateCategory
  * [admin]

* itemFeeding/recommendation
  * U02-User_recommend 初始化
* itemFeeding/favorite
  * U02-User_favorite 初始化

### 交易
* trade/create
  * T04-CreateWish 发布
* trade/prepay
  * T05-Pay 支付
* trade/payCallback
  * [server-payment]
* trade/postpay
  * T05-Pay 支付
* trade/cancel
  * U02-User_buyer 撤单
* trade/assignToMe
  * T06-Item 抢单
* trade/unassign
  * U02-User_seller 取消抢单
* trade/deliver
  * T07-Deliver 发货
* trade/receipt
  * U02-User_buyer 确认收货
* trade/complaint
  * U02-User_seller 投诉
  * U02-User_buyer 投诉
* trade/resolveComplaint
  * [admin]
* trade/markTransfered
  * [admin]
* trade/read
  * U02-User_seller TBD
  * U02-User_buyer TBD

* tradeFeeding/asSeller
  * U02-User_seller 初始化
* tradeFeeding/asBuyer
  * U02-User_buyer 初始化
* tradeFeeding/byItem
  * T06-Item 初始化
  * T06-Item 选择城市

### 数据维护
* maintenance/rebuildCountries
  * [admin]
* maintenance/rebuildBrands
  * [admin]
* maintenance/rebuildCategories
  * [admin]

# 分词服务器 Python
* segmentation/segment
  * [server-node] SearchService.rebuildName

# 支付服务器 Java
* wechat/prepay
  * [server-node] WeChatPaymentService.getPrepayId
* wechat/queryOrder
  * [server-node] WeChatPaymentService.syncStatus
* wechat/deliverNotify
  * [server-node] WeChatPaymentService.reverseSyncDelivery