### GeoService

```javascript
/**
 * 通过 Google reverseGeocoding api 查询地理位置。
 * 和 db.countries 进行比对后返回。
 * 
 * @param {object} location
 * @param {number} location.lat
 * @param {number} location.lng
 * @param {reverseGeocoding~callback} callback
 */
/**
 * @callback reverseGeocoding~callback
 * @param {string} err
 * @param {db.countries} country
 */
GeoService.reverseGeocoding = function(location, callback) {
};

/**
 * 通过经纬度比对距离差。
 * 如果距离差比较大则通过 GeoService.reverseGeocoding 比对国家信息，
 * 如果获得到国家信息和 country1 不同，则新国家作为 country2 返回，
 * 其他情况返回 null。
 * 
 * @param {object} location1
 * @param {db.country} country1
 * @param {object} location2
 * @param {differentCountries~callback} callback
 */
/**
 * @callback differentCountries~callback
 * @param {string} err
 * @param {db.country} country2
 */
GeoService.differentCountries = function(location1, country1, location2, callback) {
};
```

### SearchBuildService

```javascript
/**
 * 并发调用 
 * 		rebuildName 以获得 nameWords
 * 		rebuildCountry 以获得 countryRef, countryWords
 * 		rebuildBrand 以获得 brandRef, brandWords
 * 		rebuildCategory 以获得 categoryRef, categoryWords
 * 
 * @param {db.item} item
 * @param {enableSearch~callback} callback
 */
/**
 * @callback enableSearch~callback
 * @param {string} err
 * @param {db.item} item
 */
SearchBuildService.enableSearch = function(item, callback) {
};

/**
 * 调用分词服务获得 item.name 的分词，保存到 item.nameWords
 * 通过 _syncWords 将分词结果同步到 db.words
 * 
 * @param {db.item} item
 * @param {rebuildName~callback} callback
 */
/**
 * @callback rebuildName~callback
 * @param {string} err
 * @param {db.item} item
 */
SearchBuildService.rebuildName = function(item, callback) {
};

/**
 * 通过全文检索查询 db.counties 中 words 字段，以获得 country
 * 		如果查询失败则创建一个新的 country
 * 保存 item.countryRef, item.countryWords
 * 通过 _syncWords 将分词结果同步到 db.words
 * 
 * @param {db.item} item
 * @param {rebuildCountry~callback} callback
 */
/**
 * @callback rebuildCountry~callback
 * @param {string} err
 * @param {db.item} item
 */
SearchBuildService.rebuildCountry = function(item, callback) {
};

/** 
 * 类似 SearchBuildService.rebuildCountry
 */
SearchBuildService.rebuildBrand = function(item, callback) {
};

/**
 * 查询 db.categories 以获得 category，
 * 		如果查询失败则创建一个新的 category
 * 查询每一级 category.parentRef
 * 保存 item.categoryRef, 并将 category.name 以及所有 parentRef.name 保存为 item.categoryWords
 * 通过 _syncWords 将分词结果同步到 db.words
 * 
 * @param {db.item} item
 * @param {rebuildCategory~callback} callback
 */
/**
 * @callback rebuildCategory~callback
 * @param {string} err
 * @param {db.item} item
 */
SearchBuildService.rebuildCategory = function(item, callback) {
};

/**
 * 查询 item 所对应的 trades 的数量，作为 A
 * 查询 item 所对应的交易成功的 trades 的数量，作为 B
 * weight = A * 1 + B * 4
 * 通过 _syncWeight 将计算结果同步到 db.words 中
 * 
 * @param {db.item} item
 * @param {recalculateWeight~callback} callback
 */
/**
 * @callback recalculateWeight~callback
 * @param {string} err
 * @param {db.item} item
 */
SearchBuildService.recalculateWeight = function(item, callback) {
};

/**
 * 比较 fromWords 和 toWords 以找出减少／增加的 word
 * 调整 db.words 中相应数据的 weight
 * 
 * @param {int} type
 * @param {string[]} fromWords
 * @param {string[]} toWords
 * @param {int} weight
 * @param {_syncWords~callback} callback
 */
/**
 * @callback _syncWords~callback
 * @param {string} err
 */
SearchBuildService._syncWords = function(type, fromWords, toWords, weight, callback) {
};

/**
 * 比较 fromWords 和 toWords 以找出减少／增加的 word
 * 调整 db.words 中相应数据的 weight
 * 
 * @param {int} type
 * @param {string[]} words
 * @param {int} fromWeight
 * @param {int} toWeight
 * @param {_syncWeight~callback} callback
 */
/**
 * @callback _syncWeight~callback
 * @param {string} err
 */
SearchBuildService._syncWeight = function(type, words, fromWeight, toWeight) {
};
```

### SearchService
```javascript
/**
 * [cache]
 * 
 * 调用分词服务获得 keyword 的分词
 * 通过全文检索查询 db.items，按 textScore 排序
 *
 * @param {string} keyword
 * @param {int} pageNo
 * @param {int} pageSize
 * @param {search~callback} callback
 */
/**
 * @callback search~callback
 * @param {string} err
 * @param {db.item[]} items
 */
SearchService.search = function(keyword, pageNo, pageSize, callback) {
};
```

### SearchSuggestionService
```javascript
/**
 * @param {string} keyword
 * @param {queryXxx~callback} callback
 */
/**
 * @callback queryXxx~callback
 * @param {string} err
 * @param {string[]} suggestions
 */
SearchSuggestionService.queryXxx = function(keyword, pageNo, pageSize, callback) {
};
/**
 * 查询 db.words 中 word 以 keyword 开头的数据
 * Populate type 为 item 的数据
 * 将 item.name 以及其他 word.word 组成 suggestions 返回
 */
SearchSuggestionService.queryAny = function(keyword, pageNo, pageSize, callback) {
};

/**
 * 查询 db.items 中 name 以 keyword 开头的数据
 * 将 item.name 组成 suggestions 返回
 */
SearchSuggestionService.queryName = function(keyword, pageNo, pageSize, callback) {
};
/**
 * 查询 db.words 中 type 为国家的数据，按照 weight 排序
 * 将 word.word 组成 suggestions 返回
 */
SearchSuggestionService.queryCountry = function(keyword, pageNo, pageSize, callback) {
};
/**
 * 类似 SearchSuggestionService.queryCountry
 */
SearchSuggestionService.queryBrand = function(keyword, pageNo, pageSize, callback) {
};
```

### SearchTrendService

```javascript
/**
 * [cache]
 * 
 * @param {int} pageNo
 * @param {int} pageSize
 * @param {queryXxx~callback} callback
 */
/**
 * @callback queryXxx~callback
 * @param {string} err
 * @param {object[]} trends
 * @param {string} trends[].name
 * @param {string} trends[].icon
 * @param {int} trends[].weight
 */
SearchTrendService.queryXxx = function(pageNo, pageSize, callback) {
};
/**
 * 并发调用
 * 		SearchTrendService.queryItems, 占 pageSize 的 30%
 * 		SearchTrendService.queryCounties, 占 pageSize 的 30%
 * 		SearchTrendService.queryBrands, 占 pageSize 的 20%
 * 		SearchTrendService.queryCategories, 占 pageSize 的 20%
 * 将返回内容组合成数组返回
 */
SearchTrendService.queryKeywords = function(pageNo, pageSize, callback) {
};

/**
 * 查询 db.items，按照 weight 倒叙
 * 将 items 包装成 object 返回
 */
SearchTrendService.queryItems = function(pageNo, pageSize, callback) {
};

/** 
 * 查询 db.words 中 type 为国家的数据，根据 ref 做数据聚集，按照 weight 排序
 * Populate ref
 * 将 countries 包装成 object 返回
 */
SearchTrendService.queryCounties = function(pageNo, pageSize, callback) {
};

/** 
 * 类似 SearchTrendService.queryCounties  
 */
SearchTrendService.queryBrands = function(pageNo, pageSize, callback) {
};

/**
 * 类似 SearchTrendService.queryBrands  
 */
SearchTrendService.queryCategories = function(pageNo, pageSize, callback) {
};
```

### SearchCacheService
```javascript
/**
 * 为当前 api 保留缓存
 */
SearchCacheService.cache = function(api, args, expire) {
}

/**
 * 获取当前 api 的缓存结果
 */
SearchCacheService.get = function(api, args) {
}
```

### PaymentService

```javascript
/** 
 * 参考倾秀
 */
PaymentService.getPrepayId = function(trade, callback) {
};

/** 
 * 参考倾秀
 */
PaymentService.syncStatus = function(trade, callback) {
};

/** 
 * 参考倾秀
 */
PaymentService.reverseSyncDelivery = function(trade, callback) {
};

/**
 * 退款，将钱从平台账户转至买家账户。不会修改交易本身
 * 
 * @param {db.trade} trade
 * @param {refund~callback} callback
 */
/**
 * @callback refund~callback
 * @param {string} err
 */
PaymentService.refund = function(trade, callback) {
};

/**
 * 支付，将钱从平台账户转至卖家账户。不会修改交易本身
 * 
 * @param {db.trade} trade
 * @param {pay~callback} callback
 */
/**
 * @callback pay~callback
 * @param {string} err
 */
PaymentService.pay = function(trade, callback) {
};
```

### TradeService
```javascript
/**
 * 支付，将钱从平台账户转至卖家账户。不会修改交易本身
 * 
 * @param {db.user._id} operatorId
 * @param {db.trade} trade
 * @param {int} toStatus
 * @param {string} comment
 * @param {statusTo~callback} callback
 */
/**
 * @callback statusTo~callback
 * @param {string} err
 * @param {db.trade} trade
 */
TradeService.statusTo = function(operatorId, trade, toStatus, comment, callback) {
};
```

### NotificationService

```javascript
/**
 * 绑定用户与极光推送的 registrationId
 * 
 * @param {string} registrationId
 * @param {db.user._id} _id
 * @param {bind~callback} callback
 */
/**
 * @callback bind~callback
 * @param {string} err
 * @param {db.jPushAudiences} audience
 */
NotificationService.bind = function(registrationId, _id, callback) {
};

/**
 * 解除用户与极光推送的 registrationId 绑定
 * 
 * @param {string} registrationId
 * @param {db.user._id} [_id]
 * @param {unbind~callback} callback
 */
/**
 * @callback unbind~callback
 * @param {string} err
 */
NotificationService.unbind = function(registrationId, _id, callback) {
};

/**
 * 向用户推送每日热门商品
 */
NotificationService.notifyInChinaDaily = function(_ids, callback) {
};

/**
 * 向海外用户推送每日热门商品
 */
NotificationService.notifyInForeignCountryDaily = function(_ids, callback) {
};

/**
 * 向海外用户推送今日热门商品
 */
NotificationService.notifyGotoForeignCountry = function(_ids, callback) {
};

/**
 * 交易被在已接单状态时，买家请求撤单
 * 向卖家推送
 */
NotificationService.notifyTradeRequestCancel = function(_id, callback) {
};

/**
 * 交易被接单以后
 * 向买家推送
 */
NotificationService.notifyTradeAssigned = function(_id, callback) {
};

/**
 * 交易被取消接单以后
 * 向买家推送
 */
NotificationService.notifyTradeUnassigned = function(_id, callback) {
};

/**
 * 卖家发货以后
 * 向买家推送
 */
NotificationService.notifyTradeDelivered = function(_id, callback) {
};

/**
 * 交易被确认收货
 * 向卖家推送
 */
NotificationService.notifyTradeReceipted = function(_id, callback) {
};

/**
 * 交易被投诉
 * 向买卖双方中被投诉一方推送
 */
NotificationService.notifyTradeComplaint = function(_id, callback) {
};

/**
 * 交易投诉处理完成
 * 向买卖双方推送
 */
NotificationService.notifyTradeFinishComplaint = function(_id, callback) {
};
```

### RecommendationService

```javascript
/**
 * 通过 SearchTrendService.queryItems 查询热门商品
 * 将商品插入 rUserRecommendedItem
 *
 * @param {db.user._id} _id
 * @param {recommendItems~callback} callback
 */
/**
 * @callback recommendItems~callback
 * @param {string} err
 */
RecommendationService.recommendItems = function(_id, callback) {
};

/**
 * 通过 SearchService.search 查询该国家热门商品
 * 将商品插入 rUserRecommendedItem
 *
 * @param {db.user._id} _id
 * @param {recommendItemsInForeignCountry~callback} callback
 */
/**
 * @callback recommendItemsInForeignCountry~callback
 * @param {string} err
 */
RecommendationService.recommendItemsInForeignCountry = function(_id, callback) {
};
```