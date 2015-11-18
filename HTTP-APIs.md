# 应用服务器 Nodejs

### 通用

* [*]
```javascript
/**
 * @param {string} req.version 版本号，无论 get 或 post 都添加在请求路径后
 * @return {object} res.metadata
 * @return {string} res.metadata.err
 * @return {string} res.metadata.err.code
 * 		ERR_UNKOWN
 * @return {string} res.metadata.err.message
 * @return {object} res.data
 */
```

* [paging]
```javascript
/**
 * @param {int} [req.pageNo=1] 页号，起始为 1
 * @param {int} [req.pageSize=10] 每页数量
 * @return {int} res.metadata.numPages 总页数
 * @return {int} res.metadata.numTotal 总数量
 */
```

* [validateLogin]
```javascript
/**
 * @return {string} res.metadata.err.code
 * 		ERR_NOT_LOGGED_IN
 */
```

* [validateAdmin]
```javascript
/**
 * @return {string} res.metadata.err.code
 * 		ERR_PERMISSION_DENIED
 */
```

### 地理位置
* geo/trace
```javascript
/**
 * 将地理位置保存到 geoTraces 中
 * A，获取最后一次有 geoTrace.coutryRef 的数据
 * B，调用 GeoService.differentCountries 获取新国家信息
 * 
 * 如果 A 查询失败，或 B 获取到新国家信息成功
 * 	  更新当前 geoTrace.countryRef 以及 user.countryRef
 *    调用 RecommendationService.clear 
 * 	  如果新国家 country.iso3166 不是 CHN，
 *      调用 RecommendationService.recommendInForeignCountry 
 *      以及 NotificationService.notifyGotoForeignCountry
 * 	  如果新国家是 CHN
 * 		调用 RecommendationService.recommendItems
 * 
 * @method post
 * @param {number} req.device
 * @param {number} req.location.lat
 * @param {number} req.location.lng
 */
```

### 用户
* user/requestBindMobile
```javascript
/**
 * 验证 mobileVerification 是否已经存在，并且 create 在 1分钟以内
 * 随机生成一个 100000 - 999999 的数字，并调用 SmsService.send 发送给用户
 * 将手机号以 mobileVerification.mobile 为关键字存入 session
 * 将生成的验证码以 mobileVerification.code 为关键字存入 session
 * 将生成的时间以 mobileVerification.create 为关键字存入 session
 * 
 * @method post
 * @param {string} req.mobile
 *
 * @return {string} res.data.code
 * 		ERR_INVALID_MOBILE
 * 		ERR_FREQUENT_REQUEST
 */
```

* user/bindMobile
```javascript
/**
 * 验证 req.code 是否和 session 中的一致
 * 如果一致，将 req.mobile 存入 db
 * 
 * @method post
 * @param {string} req.code
 * @return
 * 		ERR_INVALID_CODE
 * 		ERR_MOBILE_ALREADY_EXIST
 */
```

* user/get
```javascript
/**
 * 获取当前登录用户
 * 
 * @method get
 * @return {db.user} res.data.user
 */
```

* user/loginAsGuest
```javascript
/**
 * 创建一个 User，role 为 Guest
 * 
 * @method post
 * @return {db.user} res.data.user
 */
```

* user/register
```javascript
/**
 * 验证当前 session 中的用户的 role 是否为 Guest
 *      ERR_DUPLICATE_REGISTER
 * 验证 req.mobile 是否已经和 db 中的一致
 *      ERR_INVALID_MOBILE
 * 调用 RecommendationService 向用户推荐商品
 *
 * @method post
 * @param {string} req.nickname
 * @param {string} req.password
 * @param {string} req.mobile
 * @return {db.user} res.data.user
 *      
 */
```

* user/login
```javascript
/**
 * 登录，更新 session
 * 
 * @method post
 * @param {string} req.mobile
 * @param {string} req.password
 * @return {db.user} res.data.user
 * 		ERR_INVALID_PASSWORD
 */
```

* user/loginViaWeixin
```javascript
/**
 * 微信登录
 * 如果该微信用户在 db 中不存在，则创建一个 User，role 为 Guest（类似 user/loginAsGuest）
 * 如果该微信用户在 db 中已存在，则更新 session（类似 user/login）
 * 
 * @method post
 * @param {string} req.code
 * @return {db.user} res.data.user
 */
```

* user/loginViaWeibo
```javascript
/**
 * 微博登录
 * 如果该微信用户在 db 中不存在，则创建一个 User，role 为 Guest（类似 user/loginAsGuest）
 * 如果该微信用户在 db 中已存在，则更新 session（类似 user/login）
 *
 * @method post
 * @param {string} req.access_token
 * @param {string} req.uid
 * @return {db.user} res.data.user
 */
```

* user/logout [validateLogin]
```javascript
/**
 * 登出
 *
 * @method post
 */
```

* user/bindRegistrationId
```javascript
/**
 * 调用 NotificationService.bind 绑定该 registrationId 与当前用户
 *
 * @method post
 * @param {string} req.registrationId
 * @return {db.user} res.data.user
 */
```

* user/unbindRegistrationId
```javascript
/**
 * 调用 NotificationService.unbind 解除该 registrationId 与当前用户的绑定
 *
 * @method post
 * @param {string} req.registrationId
 * @return {db.user} res.data.user
 */
```

* user/update [validateLogin]
```javascript
/**
 * 更新用户信息
 *
 * @method post
 * @param {string} [req.nickname]
 * @param {string} [req.alipay.id]
 * @return {db.user} res.data.user
 */
```

* user/updatePortrait [validateLogin][upload]
```javascript
/**
 * 上传头像
 *
 * @method post
 * @return {db.user} res.data.user
 */
```

* user/updateBackground [validateLogin][upload]
```javascript
/**
 * 上传背景
 *
 * @method post
 * @return {db.user} res.data.user
 */
```

* user/saveReceiver [validateLogin]
```javascript
/**
 * 添加／修改收货地址
 * 
 * @method post
 * @param {string} [req.uuid]
 * @param {string} req.name
 * @param {string} req.phone
 * @param {string} req.province
 * @param {string} req.address
 * @param {string} req.isDefault
 * @return {db.user} res.data.user
 * @return {string} res.data.uuid
 */
```

* user/removeReceiver [validateLogin]
```javascript
/**
 * 删除收货地址
 *
 * @method post
 * @param {string} req.uuid
 * @return {db.user} res.data.user
 */
```

* user/removeRecommendedItem [validateLogin]
```javascript
/**
 * 删除推荐商品
 *
 * @method post
 * @param {db.item._id} req._id
 * @return {db.user} res.data.user
 */
```

* user/removeAllRecommendedItems [validateLogin]
```javascript
/**
 * 删除所有推荐商品
 *
 * @method post
 * @return {db.user} res.data.user
 */
```

* user/clearSearchHistory [validateLogin]
```javascript
/**
 * 移除搜索历史
 *
 * @method post
 * @return {db.user} res.data.user
 */
```

* user/fetch
```javascript
/**
 * 批量查询用户信息
 *
 * @method get
 * @param {string[]} req._ids
 * @return {db.user[]} res.data.user
 */
```

### 搜索建议
* suggestion/* [paging]
```javascript
/**
 * @method get
 * @param {string} req.keyword
 * @return {string[]} res.data.suggestions
 */
```

* suggestion/any [paging]
```javascript
/**
 * 调用 SearchSuggestionService.queryAny
 */
```

* suggestion/name [paging]
```javascript
/**
 * 调用 SearchSuggestionService.queryName
 */
```

* suggestion/country [paging]
```javascript
/**
 * 调用 SearchSuggestionService.queryCountry
 */
```

* suggestion/brand [paging]
```javascript
/**
 * 调用 SearchSuggestionService.queryBrand
 */
```

### 搜索趋势
* trend/* [paging]
```javascript
/**
 * @method get
 * @return {object[]} res.data.trends
 * @return {string} res.data.trends[].name
 * @return {int} res.data.trends[].weight
 * @return {string} [res.data.trends[].icon]
 */
```

* trend/keywords
```javascript
/**
 * 调用 SearchTrendService.queryKeywords
 */
```

* trend/country
```javascript
/**
 * 调用 SearchTrendService.queryCounties
 */
```

* trend/brand
```javascript
/**
 * 调用 SearchTrendService.queryBrands
 */
```

* trend/category
```javascript
/**
 * 调用 SearchTrendService.queryCategories
 */
```

### 报表
* report/numTrades
```javascript
/**
 * 聚集 db.trade 获得所有订单数量，以及完成订单数量
 * 
 * @method get
 * @return {int} res.data.numTrades
 * @return {int} res.data.numCompleteTrades
 */
```

### 商品
* item/* [validateLogin]
```javascript
/**
 * @method post
 * @param {db.item._id} req._id 除了 item/create
 * @return {db.item} res.data.item
 */
```

* item/create [upload]
```javascript
/**
 * 保存上传的 1-4 张图片，保存原图以及压缩图 _640 _320 _160，并传输图片到 CDN 服务器
 * 创建 db.item
 *
 * @param {string} req.name
 * @param {string} req.brand
 * @param {string} req.country
 * @param {number} req.price
 * @param {string} req.spec
 * @param {string} req.unit
 * @param {string} [req.notes]
 *
 * 		ERR_INVALID_COUNTRY
 */
```

* item/approve [validateAdmin]
```javascript
/**
 * 将 item.approved 更新为 true
 * 将 itemRef 为该 item 的 trade.status 更新为审核通过
 */
```

* item/disapprove [validateAdmin]
```javascript
/**
 * 将 item.approved 更新为 false
 * 将 itemRef 为该 item 的 trade.status 更新为审核未通过
 */
```

* item/favorite
```javascript
/**
 * 创建 db.rUserFavoriteItem
 */
```

* item/unfavorite
```javascript
/**
 * 删除 db.rUserFavoriteItem
 */
```

* item/updateCategory
```javascript
/**
 * 更新 item.category
 * 调用 SearchBuildService.rebuildCategory
 *
 * @param {db.category._id} _categoryId
 */
```

* itemFeeding/* [paging]
```javascript
/**
 * @method get
 * @return {db.item[]} res.data.items with populate ownerRef
 * @return {boolean} res.data.items[].__context.favoritedByCurrentUser
 * @return {int} res.data.items[].__context.numTrades
 */
```

* itemFeeding/hot
```javascript
/**
 * 按照 item.weight 倒叙查询 items
 */
```

* itemFeeding/search [paging]
```javascript
/**
 * 调用 SearchService.search
 * 将 req.keyword 保存至 user.searchHistory
 *
 * @method get
 * @param {string} req.keyword
 */
```

* itemFeeding/recommendation
```javascript
/**
 * 查询 rUserRecommendedItem 获得推荐商品
 */
```

* itemFeeding/favorite
```javascript
/**
 * 查询当前用户收藏的 item
 */
```

### 交易
* trade/* [validateLogin]
```javascript
/**
 * @method post
 * @param {db.trade._id} req._id 除了 trade/create
 * @return {db.trade} res.data.trade
 */
```

* trade/create
```javascript
/**
 * 创建 db.trade，status 为 0
 *
 * @param {string} req.itemRef
 * @param {int} req.quantity
 */
```

* trade/updateReceiver
```javascript
/**
 * 保存收获地址
 *
 * @param {string} req.receiver.name
 * @param {string} req.receiver.phone
 * @param {string} req.receiver.province
 * @param {string} req.receiver.address
 */
```

* trade/prepay
```javascript
/**
 * @param {object} [req.pay.alipay]
 * @param {object} [req.pay.weixin]
 *
 * 调用 PaymentService.getPrepayId 更新交易
 */
```

* trade/payCallback
```javascript
/**
 * 更新 trade 的支付宝／微信支付信息，
 *   如果对应 item.status 为审核中，则新状态为 审核中
 *   如果对应 item.status 为审核通过，则新状态为 审核通过
 *   如果对应 item.status 为审核失败，则新状态为 审核失败
 * 调用 TradeService.statusTo 更新交易状态
 * 如果是支付宝交易，且 ownerRef.alipay.id 为空，则将 trade.pay.alipay.buyer_id 复制到 ownerRef.alipay.id
 * 
 */
```

* trade/postpay
```javascript
/**
 * 调用 PaymentService.syncStatus 更新交易
 */
```

* trade/cancel
```javascript
/**
 * 如果当前 trade.assigneeRef 为空，则新状态为 已撤单
 * 如果对应 trade.assigneeRef 不为空，则新状态为 请求撤单中
 * 调用 TradeService.statusTo 更新交易状态
 */
```

* trade/assignToMe
```javascript
/**
 * 更新 trade.assigneeRef
 * 调用 TradeService.statusTo 更新交易状态
 */
```

* trade/unassign
```javascript
/**
 * 更新 trade.assigneeRef
 * 调用 TradeService.statusTo 更新交易状态
 */
```

* trade/deliver
```javascript
/**
 * 更新 trade.delivery.*
 * 调用 TradeService.statusTo 更新交易状态
 * 调用 PaymentService.reverseSyncDelivery 更新交易
 *
 * @param {string} req.company
 * @param {string} req.trackingId
 */
```

* trade/receipt
```javascript
/**
 * 调用 TradeService.statusTo 更新交易状态
 */
```

* trade/complaint [upload]
```javascript
/**
 * 保存上传的投诉图片
 * 往 trade.complaints 中添加一个元素
 * 调用 TradeService.statusTo 更新交易状态
 * 
 * @param {string} req.problem
 */
```

* trade/resolveComplaint
```javascript
/**
 * 更新 trade.complaints[]
 * trade.complaints[].staffRef 为当前登录用户
 * 调用 TradeService.statusTo 更新交易状态
 * 
 * @param {string} req.index
 * @param {string} req.notes
 */
```

* trade/markTransfered
```javascript
/**
 * 更新 trade.transfer
 * 调用 TradeService.statusTo 更新交易状态
 *
 * @param {string} direction 枚举 "buyer", "seller"
 * @param {string} [req.weixin.transaction_id]
 * @param {string} [req.alipay.trade_no]
 */
```

* trade/read
```javascript
/**
 * 移除相关 user.unread.tradeRefs
 */
```

* trade/query
```javascript
/**
 * @method get
 * @return {db.trade} res.data.trade, populate itemRef, ownerRef, assigneeRef
 */
```

* tradeFeeding/* [paging]
```javascript
/**
 * @method get
 * @return {db.trade[]} res.data.trades, populate itemRef
 */
```

* tradeFeeding/asSeller [validateLogin]
```javascript
/**
 * 查询 assigneeRef 为当前登录用户的交易
 *
 * @param {int[]} [req.statuses]
 */
```

* tradeFeeding/asBuyer [validateLogin]
```javascript
/**
 * 查询 ownerRef 为当前登录用户的交易
 *
 * @param {int[]} [req.statuses]
 */
```

* tradeFeeding/byItem
```javascript
/**
 * 查询该商品对应的交易
 *
 * @param {db.item._id} req._id
 */
```

### 数据维护
* maintenance/rebuildCountries
```javascript
/**
 * 清空 db.words 中 type 为国家的数据
 * 遍历 db.items，调用 SearchBuildService.rebuildCountry
 */
```

* maintenance/rebuildBrands
```javascript
/**
 * 参考 maintenance/rebuildCountries
 */
```

* maintenance/rebuildCategories
```javascript
/**
 * 参考 maintenance/rebuildCountries
 */
```

# 分词服务器 Python
* segmentation/segment
```javascript
/**
 * @method get
 * @param {string} req.input 需要进行分词的句子
 * @return {string} res.result
 */
```

# 支付服务器 Java
* wechat/prepay
```javascript
/**
 * 参考倾秀
 */
```

* wechat/queryOrder
```javascript
/**
 * 参考倾秀
 */
```

* wechat/deliverNotify
```javascript
/**
 * 参考倾秀
 */
```