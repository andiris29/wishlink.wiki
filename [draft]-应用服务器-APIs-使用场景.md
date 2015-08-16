# App

### N/A
* 位置变化: geo/updateLocation

### T01-Search
* 初始化: bi/trend
* 每隔6秒: bi/trend
* 输入关键字: search/suggestion

### T02-SearchResult
* 初始化: search/search
* 输入关键字: search/suggestion
* 搜索: search/search

### T03-SearchHelper
* 初始化: bi/trend
* 输入关键字: search/suggestion

### T04-CreateTrade
* 发布: item/create

### T05-Pay
* 初始化: item/query
* 确定付款: trade/create, trade/prepay, trade/refreshPaymentStatus

### T06-Item
* 初始化: item/query, trade/queryByItem
* 选择城市: trade/queryByItem
* 抢单: geo/updateLocation, trade/accept

### T07-Deliver
* 发货: trade/deliver

### T08-CreateComplaint [TBD]

### T09-ComplaintStatus [TBD]

### T10-Messaging

### U01-Login
* 微信登录: user/loginViaWeixin
* 微博登录: user/loginViaWeibo

### U02-User_seller
* 初始化: trade/queryAsSeller
* 取消抢单: trade/abandon
* 投诉: trade/complain

### U02-User_buyer
* 初始化: trade/queryAsBuyer
* 撤单: trade/cancel
* 确认收货: trade/receive
* 投诉: trade/complain

### U02-User_recommend
* 初始化: feeding/recommend

### U02-User_favorite
* 初始化: feeding/favorite

### U03-UserSetting
* 编辑头像: user/updatePortrait
* 编辑背景: user/updateBackground
* 编辑昵称: user/update
